# Expansion API

Reusable rendering building blocks layered on top of core. Borrows core handles, never owns them (rule 2). Skip whatever you don't use; every uninitialised module costs zero (rule 19).

Header source of truth: [`layers/expansion/VCKExpansion.h`](https://github.com/vKexterPLv/Vulkan-Core-Kit/blob/VCK/layers/expansion/VCKExpansion.h) and [`VCKMath.h`](https://github.com/vKexterPLv/Vulkan-Core-Kit/blob/VCK/layers/expansion/VCKMath.h).

---

## `VulkanOneTimeCommand`

What it owns: a single transient `VkCommandBuffer` allocated from `VulkanCommand`'s pool, used for setup-time uploads (mesh / texture staging). Submits to `device.GetGraphicsQueue()` and waits on a one-shot fence.

```cpp
VulkanOneTimeCommand otc;
otc.Begin(device, command);
// vkCmdCopyBuffer / vkCmdCopyBufferToImage / barriers...
vkCmdCopyBuffer(otc.Cmd(), staging.GetBuffer(), dst.GetBuffer(), 1, &region);
otc.End();
```

`End()` waits the fence; the buffer + fence are freed before it returns. `VulkanMesh::Upload` and `VulkanTexture::CreateFromPixels` use this internally — you'll only construct one yourself for custom uploads.

---

## `VulkanFramebufferSet`

What it owns: one `VkFramebuffer` per swapchain image, bound to a render pass. Recreated on resize.

```cpp
VulkanFramebufferSet fbs;
fbs.Initialize(device, swapchain, pipeline);                 // colour-only
fbs.Initialize(device, swapchain, pipeline, depthBuffer);    // colour + depth

VkFramebuffer fb = fbs.Get(imageIndex);
uint32_t      n  = fbs.Count();

fbs.Recreate(pipeline);                          // call after swapchain.Recreate
fbs.Recreate(pipeline, depthBuffer);             // depth variant

fbs.Shutdown();
```

`HandleLiveResize` calls `Recreate` for you. Manual users: drain in-flight work first, recreate the swapchain, then recreate the framebuffers.

---

## `HandleLiveResize`

One-call resize for resizable windows. Two overloads (colour-only and colour+depth) live in `VCKExpansion.h`; the scheduler-aware overloads live in `VCKExecution.h`.

```cpp
// In every frame, before BeginFrame / vkAcquireNextImageKHR:
VCK::HandleLiveResize(window, device, swapchain, framebuffers, pipeline);
VCK::HandleLiveResize(window, device, swapchain, framebuffers, pipeline, depth);

// Scheduler-aware (lives in execution layer):
VCK::HandleLiveResize(window, swapchain, framebuffers, pipeline, scheduler);
VCK::HandleLiveResize(window, swapchain, framebuffers, pipeline, depth, scheduler);
```

The non-scheduler overloads call `vkDeviceWaitIdle` + `swapchain.Recreate(w, h)` + `framebuffers.Recreate(...)`. The scheduler-aware overloads call `scheduler.DrainInFlight()` + `swapchain.Recreate(w, h, /*drainedExternally=*/true)` so independent compute / transfer queues keep moving (rule 4).

Returns `true` when a resize actually happened. Logs via `VCKLog::Notice("LiveResize", ...)`.

---

## `VulkanDepthBuffer`

What it owns: one depth `VulkanImage` (format auto-picked from `D32_SFLOAT` / `D32_SFLOAT_S8_UINT` / `D24_UNORM_S8_UINT`).

```cpp
VulkanDepthBuffer depth;
depth.Initialize(device, swapchain.GetExtent().width, swapchain.GetExtent().height);

VkImageView view = depth.GetImageView();
VkFormat    fmt  = depth.GetFormat();

depth.Recreate(newWidth, newHeight);   // on resize
depth.Shutdown();
```

Pair with `framebuffers.Initialize(device, swapchain, pipeline, depth)` and the depth-aware `pipeline.Initialize` overload.

---

## `VulkanSampler`

What it owns: a `VkSampler`. Two factory methods cover the common cases.

```cpp
VulkanSampler s;
s.CreateLinear(device);    // VK_FILTER_LINEAR, REPEAT, anisotropy when supported
// or:
s.CreateNearest(device);   // VK_FILTER_NEAREST, REPEAT, no anisotropy

VkSampler vks = s.GetSampler();
s.Shutdown();
```

Need a custom address mode / mip mode? Build the `VkSampler` yourself with `vkCreateSampler` — `VulkanSampler` is a convenience, not a wall (rule 9).

---

## `VulkanTexture`

What it owns: a sampled `VulkanImage` (`R8G8B8A8_SRGB`) + a linear `VulkanSampler`. Upload pixels with one call.

```cpp
VulkanTexture tex;
tex.CreateFromPixels(device, command, pixels, width, height);

VkImageView view    = tex.GetImageView();
VkSampler   sampler = tex.GetSampler();

tex.Shutdown();
```

Pixel layout: `R8G8B8A8`, tightly packed, top-left origin. Internally stages through a `VmaAllocation` + `VulkanOneTimeCommand`. Use `VulkanMipmapGenerator` when you want a mip chain.

---

## `VulkanMesh`

What it owns: a vertex buffer + optional index buffer, both GPU-local. Staging happens internally through `VulkanOneTimeCommand`.

```cpp
VulkanMesh mesh;
mesh.Upload(device, command,
            vertices,                      // const void*
            sizeof(Vertex) * vertexCount,  // VkDeviceSize: TOTAL vertex byte count
            vertexCount,
            indices,                       // const uint32_t*  (or nullptr for non-indexed)
            indexCount);                   // 0 for non-indexed

// inside an open render pass:
mesh.RecordDraw(cmd);

mesh.Shutdown();
```

The second argument is the *total byte count* of the vertex buffer, not per-vertex stride. Forgetting that uploads only one vertex of data and the mesh renders garbage — same gotcha called out in `EasyCubeExample`.

`RecordDraw` binds the vertex buffer at binding 0, optionally binds the index buffer, and issues `vkCmdDrawIndexed` (or `vkCmdDraw` when no indices).

---

## `VulkanDescriptorLayoutBuilder`

Fluent builder for `VkDescriptorSetLayout`. Caller owns the returned handle.

```cpp
VkDescriptorSetLayout layout = VulkanDescriptorLayoutBuilder{}
    .Add(0, VK_DESCRIPTOR_TYPE_UNIFORM_BUFFER,         VK_SHADER_STAGE_VERTEX_BIT)
    .Add(1, VK_DESCRIPTOR_TYPE_COMBINED_IMAGE_SAMPLER, VK_SHADER_STAGE_FRAGMENT_BIT)
    .Build(device);

// ... use ...

vkDestroyDescriptorSetLayout(device.GetDevice(), layout, nullptr);
```

---

## `VulkanDescriptorPool`

Pre-allocates `MAX_FRAMES_IN_FLIGHT` descriptor sets from one layout, single descriptor type. Pairs with `VulkanUniformSet<T>`.

```cpp
VulkanDescriptorPool pool;
pool.Initialize(device, layout, VK_DESCRIPTOR_TYPE_UNIFORM_BUFFER);

VkDescriptorSet set = pool.GetSet(frameIndex);

pool.Shutdown();
```

---

## `VulkanUniformSet<T>`

Per-frame typed UBO. Owns `MAX_FRAMES_IN_FLIGHT` `VulkanBuffer`s and points the descriptor sets from `VulkanDescriptorPool` at them.

```cpp
struct CameraUBO { Mat4 view; Mat4 proj; };

VulkanUniformSet<CameraUBO> ubo;
ubo.Initialize(device, pool, /*binding=*/0);

// every frame:
ubo.Write(frameIndex, cam);
VkDescriptorSet set = ubo.GetSet(frameIndex);
vkCmdBindDescriptorSets(cb, VK_PIPELINE_BIND_POINT_GRAPHICS,
                        pipelineLayout, 0, 1, &set, 0, nullptr);

ubo.Shutdown();
```

`Write` is a memcpy into the persistently-mapped CPU-visible buffer — no staging.

---

## `VulkanDescriptorAllocator`

Multi-type descriptor pool with explicit per-type counts. Use when `VulkanDescriptorPool` (single-type) isn't enough.

```cpp
VulkanDescriptorAllocator alloc;
alloc.Initialize(device, /*maxSets=*/8,
    {{ VK_DESCRIPTOR_TYPE_UNIFORM_BUFFER,         4 },
     { VK_DESCRIPTOR_TYPE_COMBINED_IMAGE_SAMPLER, 2 }});

VkDescriptorSet s = alloc.Allocate(layout);

alloc.Shutdown();   // pool destruction frees all sets
```

---

## `VulkanModelPipeline`

A fully-wired pipeline with the standard model-rendering descriptor layout: set 0 / binding 0 = UBO (vertex), set 1 / binding 0 = combined image sampler (fragment), plus a 64-byte vertex push constant. Uses `VulkanPipeline`'s render pass; doesn't own one of its own.

```cpp
VulkanModelPipeline mp;
mp.Initialize(device, pipeline.GetRenderPass(), shaders, vertexInput);
// MSAA variant:
mp.Initialize(device, pipeline.GetRenderPass(), shaders, vertexInput,
              swapchain.GetMSAASamples());

VkPipeline            p   = mp.GetPipeline();
VkPipelineLayout      pl  = mp.GetPipelineLayout();
VkDescriptorSetLayout s0  = mp.GetSet0Layout();
VkDescriptorSetLayout s1  = mp.GetSet1Layout();

mp.Shutdown();
```

The MSAA overload's `samples` argument must match the render pass's colour attachment samples (`swapchain.GetMSAASamples()`).

---

## `VulkanMipmapGenerator`

Generates a mip chain on the GPU via `vkCmdBlitImage`. Used by texture loaders that want streaming mip levels.

See [`layers/expansion/VCKExpansion.h`](https://github.com/vKexterPLv/Vulkan-Core-Kit/blob/VCK/layers/expansion/VCKExpansion.h) — class [12] in the file.

---

## `VertexLayout`

Fluent builder for `VkVertexInputBindingDescription` + `VkVertexInputAttributeDescription[]`.

```cpp
enum class VertexAttrType { Float, Vec2, Vec3, Vec4, U8x4_UNorm /* etc */ };

VertexLayout vl;
vl.Add("position", VertexAttrType::Vec3)
  .Add("normal",   VertexAttrType::Vec3)
  .Add("uv",       VertexAttrType::Vec2);

uint32_t                         stride = vl.Stride();
VkVertexInputBindingDescription  bind   = vl.Binding(0);
auto                             attrs  = vl.Attributes(0);    // std::vector<...>

VulkanPipeline::VertexInputInfo vi;
vi.Bindings   = { bind };
vi.Attributes = attrs;
```

Names are debug aids — locations are assigned in declaration order matching the `layout(location = N)` in the shader. The result is a real `VkVertexInputBindingDescription` you can also pass to `vkCmdBindVertexBuffers` directly.

---

## `PushConstants`

Fluent builder for a `VkPushConstantRange` and a typed CPU-side buffer of name → value mappings.

```cpp
enum class PushConstType { Float, Vec2, Vec3, Vec4, Mat4, Int, UInt };

PushConstants pc;
pc.Declare("model", PushConstType::Mat4)
  .Declare("tint",  PushConstType::Vec4);

uint32_t           bytes = pc.Size();
VkPushConstantRange rng  = pc.Range(VK_SHADER_STAGE_VERTEX_BIT
                                    | VK_SHADER_STAGE_FRAGMENT_BIT);

// use rng inside VulkanPipeline::Config::pushConstantRanges
pcfg.pushConstantRanges = { pc.Range(VK_SHADER_STAGE_VERTEX_BIT) };

// per-draw:
pc.Set("model", modelMatrix);
pc.Set("tint",  Vec4{1, 0.7f, 0.4f, 1.0f});
pc.Apply(cmd, pipelineLayout, VK_SHADER_STAGE_VERTEX_BIT);
```

`Set` overloads exist for `float`, `Vec2`, `Vec3`, `Vec4`, `Mat4`, `int32_t`, `uint32_t`. `Apply` issues one `vkCmdPushConstants` covering the whole declared block.

---

## `Primitives`

CPU-side mesh generators. Each returns a `Primitives::Mesh{ positions, normals, uvs, indices }`. VCK does not retain these — you upload to a `VulkanMesh` and let the temporary go (rule 22).

```cpp
namespace Primitives {
    struct Mesh {
        std::vector<Vec3>     positions;
        std::vector<Vec3>     normals;
        std::vector<Vec2>     uvs;
        std::vector<uint32_t> indices;
    };

    Mesh Cube  (float size = 1.0f);
    Mesh Plane (float width = 1.0f, float height = 1.0f);
    Mesh Sphere(float radius = 0.5f, int rings = 16, int sectors = 32);
    Mesh Quad  ();
    Mesh Line  (const Vec3& a, const Vec3& b);
}
```

`Cube`: 6 quads, normals per-face, UVs per-face. `Plane`: XZ-plane, Y up, normals `{0, 1, 0}`. `Sphere`: lat-long sphere with adjustable tessellation. `Quad`: a unit XY-plane in NDC. `Line`: two endpoints, no indices (use `VK_PRIMITIVE_TOPOLOGY_LINE_LIST`).

---

## `VCKMath`

Types: `Vec2`, `Vec3`, `Vec4`, `Mat4` (column-major, `At(row, col)` accessor — never `m[row][col]`).

Helpers:

```cpp
Mat4 Identity();
Mat4 Translate(const Vec3&);
Mat4 Rotate   (const Vec3& axis, float radians);
Mat4 Scale    (const Vec3&);

Mat4 LookAt   (const Vec3& eye, const Vec3& target, const Vec3& up);
Mat4 Perspective (float fovYRadians, float aspect, float zNear, float zFar);
Mat4 Orthographic(float left, float right, float bottom, float top, float zNear, float zFar);

Vec3  Normalize(const Vec3&);
float Dot      (const Vec3&, const Vec3&);
Vec3  Cross    (const Vec3&, const Vec3&);
float Radians  (float degrees);
```

Right-handed. A target one unit ahead of `eye` toward `-Z` lands at view-space `z = -1` (rule 14: asserted in the test harness).

---

## What's next

- [Execution Layer](Execution-Layer) — `FrameScheduler`, `JobGraph`, `GpuSubmissionBatcher`
- [Cookbook](Cookbook) — copy-paste recipes that use these classes
