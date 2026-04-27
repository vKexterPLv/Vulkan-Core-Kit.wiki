# VMM — Vulkan Memory Manager

Three-layer memory subsystem for renderers that outgrow ad-hoc `VmaCreateBuffer` calls. Optional like the rest of expansion / execution — every uninitialised module costs zero (rule 19).

Header source of truth: [`layers/vmm/VulkanMemoryManager.h`](https://github.com/vKexterPLv/Vulkan-Core-Kit/blob/VCK/layers/vmm/VulkanMemoryManager.h).

## Three layers

```
┌──────────────────────────────────────────────────────────────────┐
│ LAYER 3 — Pools / strategies     (VulkanMemoryManager)           │
│   Staging ring, transient sub-allocator, persistent allocator,   │
│   frame boundaries (BeginFrame / EndFrame / FlushStaging).       │
├──────────────────────────────────────────────────────────────────┤
│ LAYER 2 — Lifetime tracking      (VmmRegistry)                   │
│   Tags every alloc with Lifetime + ResourceInfo. Knows what      │
│   exists and why. Auto-frees TransientFrame at next frame start. │
├──────────────────────────────────────────────────────────────────┤
│ LAYER 1 — Raw allocation         (VmmRawAlloc)                   │
│   Stateless factory over VMA. CreateBuffer / CreateImage /       │
│   FreeBuffer / FreeImage. Caller owns the result.                │
└──────────────────────────────────────────────────────────────────┘
```

You can use any layer in isolation — call `VmmRawAlloc::CreateVertex` directly and skip layers 2 / 3 if all you need is a buffer.

---

## `VmmBuffer` / `VmmImage`

Plain structs holding the raw handles. `VmmBuffer` exposes a `mapped` pointer when the allocation is host-visible, plus an `Upload(data, bytes, offset)` convenience that's just `memcpy` into the persistent map.

```cpp
struct VmmBuffer {
    VkBuffer      buffer;
    VmaAllocation alloc;
    VkDeviceSize  size;
    void*         mapped;     // null when GPU-only
    uint32_t      id;         // 0 = untracked

    bool IsValid()  const;
    bool IsMapped() const;
    void Upload(const void* data, VkDeviceSize bytes, VkDeviceSize offset = 0) const;
};

struct VmmImage {
    VkImage       image;
    VkImageView   view;
    VmaAllocation alloc;
    VkFormat      format;
    uint32_t      width, height, mipLevels;
    uint32_t      id;

    bool IsValid() const;
};
```

---

## `VmmRawAlloc`

Stateless factory. Caller owns the result. Use directly when lifetime tracking would be overhead.

```cpp
VmmBuffer staging  = VmmRawAlloc::CreateStaging(device, 1024 * 1024);
VmmBuffer vbo      = VmmRawAlloc::CreateVertex (device, vertBytes);
VmmBuffer ibo      = VmmRawAlloc::CreateIndex  (device, indexBytes);
VmmBuffer ubo      = VmmRawAlloc::CreateUniform(device, sizeof(MyUBO));

VmmBuffer custom   = VmmRawAlloc::CreateBuffer(device,
                                               size,
                                               VK_BUFFER_USAGE_STORAGE_BUFFER_BIT,
                                               VMA_MEMORY_USAGE_GPU_ONLY,
                                               /*persistentMap=*/false);

VmmImage  img      = VmmRawAlloc::CreateImage(device, w, h,
                                              VK_FORMAT_R8G8B8A8_SRGB,
                                              VK_IMAGE_USAGE_SAMPLED_BIT |
                                              VK_IMAGE_USAGE_TRANSFER_DST_BIT,
                                              VK_IMAGE_ASPECT_COLOR_BIT,
                                              /*mipLevels=*/1);

// you free what you create:
VmmRawAlloc::FreeBuffer(device, vbo);
VmmRawAlloc::FreeImage (device, img);
```

`CreateStaging` and `CreateUniform` return host-visible buffers with `mapped != nullptr`. The vertex / index variants are GPU-only and need staging.

---

## `Lifetime` and `VmmRegistry`

Layer 2 tags every allocation made through `VulkanMemoryManager` with one of four lifetimes:

| Lifetime | Freed at | Use for |
|---|---|---|
| `TransientFrame` | start of the next cycle on this slot | Per-frame scratch (per-frame VBOs, debug shapes) |
| `FrameBuffered` | shutdown | One copy per `MAX_FRAMES_IN_FLIGHT` slot (per-frame UBOs, per-frame staging) |
| `Persistent` | shutdown or explicit `FreeBuffer` / `FreeImage` | Long-lived assets (terrain mesh, textures) |
| `Manual` | caller frees | Tracked for debug only |

```cpp
VmmRegistry& reg = vmm.Registry();
VmmBuffer*  buf  = reg.FindBuffer(id);     // null when unknown / freed
VmmImage*   img  = reg.FindImage (id);
```

Don't construct `VmmRegistry` yourself — `VulkanMemoryManager` owns one.

---

## `VulkanMemoryManager`

The orchestrator. Wires layers 1 + 2, adds a staging ring, a per-frame transient sub-allocator, and a persistent pool.

### Init

```cpp
VulkanMemoryManager::Config vmmCfg;
vmmCfg.stagingRingSize    = 32 * 1024 * 1024;   // default
vmmCfg.transientBlockSize =  8 * 1024 * 1024;   // default

VulkanMemoryManager vmm;
vmm.Initialize(device, command, vmmCfg);
```

`Initialize` allocates the staging ring + per-slot transient blocks; both freed by `Shutdown`. Pair with `command` to get a per-frame staging command buffer.

### Frame boundary

```cpp
vmm.BeginFrame(frameIndex, scheduler.AbsoluteFrame());

// ... record staging / transient allocs through the frame ...

vmm.EndFrame(frameIndex);   // submits staging cmd, advances ring tail
```

`BeginFrame` resets the transient pool for `frameIndex` and reclaims `TransientFrame` resources from the previous cycle. `EndFrame` submits any pending staging commands and advances the ring.

### Staging — CPU → GPU

```cpp
VmmBuffer dstVbo = vmm.AllocPersistent("terrain_vbo",
                                       vertBytes,
                                       VK_BUFFER_USAGE_VERTEX_BUFFER_BIT
                                       | VK_BUFFER_USAGE_TRANSFER_DST_BIT);

vmm.StageToBuffer(dstVbo, cpuVerts, vertBytes);
vmm.FlushStaging();      // blocking — only safe outside the frame loop (init time)
```

`StageToBuffer` and `StageToImage` claim a chunk of the staging ring, `memcpy` the data, record `vkCmdCopyBuffer` / `vkCmdCopyBufferToImage` into the staging command. Submission happens at `EndFrame` (or `FlushStaging` if you need synchronous behaviour during init).

Returns `false` when the ring is full — bump `stagingRingSize` or split your upload across frames.

### Transient — per-frame scratch

```cpp
VmmBuffer dyn = vmm.AllocTransient(frameIndex,
                                   "ui_verts",
                                   neededBytes,
                                   VK_BUFFER_USAGE_VERTEX_BUFFER_BIT);

dyn.Upload(uiVerts, neededBytes);     // host-visible — direct memcpy
// ... vkCmdBindVertexBuffers(...) ...
// no Free call — auto-reclaimed at next BeginFrame(frameIndex)
```

Sub-allocates from the per-slot transient block. `debugName` must outlive the frame (use a string literal). Overflow falls back to a one-off `VmmRawAlloc` call so you don't crash mid-frame.

### Persistent

```cpp
VmmBuffer  vbo = vmm.AllocPersistent("level_geom",
                                     vertBytes,
                                     VK_BUFFER_USAGE_VERTEX_BUFFER_BIT
                                     | VK_BUFFER_USAGE_TRANSFER_DST_BIT);

VmmImage   tex = vmm.AllocPersistentImage("brick_albedo",
                                          512, 512,
                                          VK_FORMAT_R8G8B8A8_SRGB,
                                          VK_IMAGE_USAGE_SAMPLED_BIT
                                          | VK_IMAGE_USAGE_TRANSFER_DST_BIT,
                                          VK_IMAGE_ASPECT_COLOR_BIT,
                                          /*mipLevels=*/1);

vmm.StageToBuffer(vbo, cpuVerts, vertBytes);
vmm.StageToImage (tex, pixels,   pixelBytes, 512, 512);
vmm.FlushStaging();

// ... use forever ...

vmm.FreeBuffer(vbo);          // optional — Shutdown frees if you forget
vmm.FreeImage (tex);
```

Persistent allocs live until `vmm.Shutdown()` or an explicit `Free*` call. The registry tracks them so `LogStats()` can print what's still alive.

### Shutdown

```cpp
vmm.Shutdown();   // frees all Persistent + FrameBuffered, releases ring + transient blocks
```

Strict reverse order (rule 3): VMM shuts down before `command` and `device`.

---

## Frame loop with the scheduler

```cpp
vmm.BeginFrame(scheduler.CurrentSlot(), scheduler.AbsoluteFrame());

Frame& f = scheduler.BeginFrame();
// vkAcquireNextImageKHR ...
// record render pass into f.PrimaryCmd() ...
// also, e.g.:
VmmBuffer dyn = vmm.AllocTransient(f.Slot(), "particles", bytes,
                                   VK_BUFFER_USAGE_VERTEX_BUFFER_BIT);
dyn.Upload(particles, bytes);
// bind dyn, draw ...

f.QueueGraphics();
scheduler.EndFrame();
// vkQueuePresentKHR ...

vmm.EndFrame(f.Slot());
```

`BeginFrame` / `EndFrame` on `vmm` and `scheduler` are independent; their slot indices come from the same source (`scheduler.CurrentSlot()`).

---

## `VmmRawAlloc` vs `VulkanMemoryManager` — when to pick which

Use `VmmRawAlloc` directly when:
- The buffer is created once at init and freed at shutdown (mesh / texture — `VulkanMesh` and `VulkanTexture` already do this).
- You don't need staging, transient pooling, or registry tracking.

Use `VulkanMemoryManager` when:
- Per-frame scratch buffers (transient).
- You need batched staging that doesn't block the frame.
- You want `LogStats()` and registry-driven debug visibility.

Both are valid (rule 9 — escape hatches).

---

## What's next

- [Cookbook](Cookbook) — recipes that use VMM (staging, transient draws, GPU-driven).
- [Examples](Examples) — `VMMExample` shows all three layers in one app.
- [Design](Design) — rule 22 (frame is a container) and the principles VMM enforces.
