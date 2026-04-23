<div align="center">

# Build your first app · Hello VCK

A per-line walkthrough of the smallest VCK program that actually draws something.
Every call gets a **why** — when you'd use it, what it owns, what you can omit.

~15 min read · fits the **1-hour onboarding** budget.

</div>

---

If you just want the runnable version: [`example/HelloExample/`](https://github.com/vKexterPLv/VCK/tree/VCK/example/HelloExample) is the three-file source. Build it with `example/build.bat [4]` on Windows or `./example/build.sh` then pick `[4]` on Linux/macOS.

This page walks the program top-to-bottom, grouping calls into 6 stages:

1. [Window](#1-window) — your OS surface, cross-platform.
2. [Config](#2-config) — knobs you want to change from default.
3. [Core init chain](#3-core-init-chain) — context → device → swapchain → pipeline → command → sync.
4. [Expansion + execution](#4-expansion--execution) — framebuffer + frame scheduler.
5. [Per-frame loop](#5-per-frame-loop) — poll, resize, record, submit, present.
6. [Shutdown](#6-shutdown) — reverse of init.

---

## 1. Window

```cpp
VCK::Window           window;
VCK::WindowCreateInfo wci;
wci.width     = 1280;
wci.height    = 720;
wci.title     = "Hello VCK";
wci.resizable = true;     // this enables the live-resize pipeline below
window.Create(wci);
```

**Why you might need this:** VCK doesn't ship a window or an input loop — it asks for one. `VCK::Window` is a thin cross-platform facade around GLFW that exposes exactly what the rest of the kit needs: a native handle, a framebuffer size, a minimised flag, and resize/refresh callbacks. **You never see raw `GLFWwindow*` or `HWND` in user code.**

**What you can omit:**
- `wci.resizable = false` turns off the live-resize path. You can skip `HandleLiveResize` later.
- Bring your own window: every `Initialize(Window&, Config)` has a raw-handle twin (`Initialize(HWND, HINSTANCE, Config)` on Windows; surface-extension overload everywhere). VCK is a library, not a framework.

---

## 2. Config

```cpp
VCK::Config cfg;
// Defaults are fine for a first app. Common knobs:
cfg.swapchain.presentMode = VCK::PresentMode::Mailbox;    // Auto | Fifo | Mailbox | Immediate
cfg.sync.framesInFlight   = 2;                            // clamped to MAX_FRAMES_IN_FLIGHT (3)
cfg.aa.technique          = VCK::AATechnique::Auto;       // 5-step detect at Swapchain::Initialize
cfg.aa.forwardRenderer    = true;                         // detector input
cfg.aa.supportsMotionVectors = false;                     // detector input
// cfg.debug              = true;                         // surface VCKLog Info lines
```

**Why you might need this:** every `Initialize` has both a zero-arg and a `(Config)` overload. `Config` is a single struct with nested per-class sub-structs (`context`, `device`, `swapchain`, `pipeline`, `sync`, `aa`) — pass one and only the knobs you touch override the defaults.

**Notable defaults worth knowing:**

| Knob | Default | What it does |
|------|---------|--------------|
| `swapchain.presentMode` | `Auto` | Mailbox if available, else FIFO. Always logs a `Notice` with the pick. |
| `swapchain.msaaSamples` | `MSAA_AUTO` (0) | Detector picks a sample count from heap size + device type. |
| `sync.framesInFlight` | `2` | `1` = lockstep, `2-3` = pipelined. Clamped silently (with a `Warn`) to `MAX_FRAMES_IN_FLIGHT`. |
| `aa.technique` | `Auto` | 5-step decision tree runs once. `GetAATechnique()` reads the pick back. |
| `debug` | `false` | `Info` lines are suppressed; `Notice` / `Warn` / `Error` always surface. |

Full enum / knob list: top of [`VCK.h`](https://github.com/vKexterPLv/VCK/blob/VCK/VCK.h).

---

## 3. Core init chain

```cpp
VCK::VulkanContext   ctx;
VCK::VulkanDevice    dev;
VCK::VulkanSwapchain sc;
VCK::VulkanPipeline  pipe;
VCK::VulkanCommand   cmd;
VCK::VulkanSync      sync;

ctx .Initialize(window,                                       cfg);
dev .Initialize(ctx,                                          cfg);
sc  .Initialize(dev, ctx, window.GetWidth(), window.GetHeight(), cfg);
pipe.Initialize(dev, sc, shaders, vertexInput);
cmd .Initialize(dev,                                          cfg);
sync.Initialize(dev,                                          cfg);
```

Called in order. Each object owns exactly one thing and has a matching `Shutdown()`.

### `VulkanContext` — `VkInstance` + debug messenger + surface

**Why:** every Vulkan program needs an instance. Context also creates the platform surface (`VkSurfaceKHR`) from the window. Pass `cfg.context.enableValidation = true` to turn on the Khronos validation layer — recommended during development, leave off in release.

### `VulkanDevice` — `VkPhysicalDevice` + `VkDevice` + queues

**Why:** picks a discrete GPU by default (integrated is allowed if no discrete is present), enables the features VCK needs, and creates queues. `dev.GetGraphicsQueue()` / `dev.GetPresentQueue()` get you the raw `VkQueue`s if you need to submit manually.

### `VulkanSwapchain` — `VkSwapchainKHR` + MSAA resolve + AA pick

**Why:** this is where **AA auto-detect runs** if `cfg.aa.technique == Auto`. The 5-step decision tree fires once, logs the pick via `VCKLog::Notice("AA", ...)`, and stores the result. `sc.GetAATechnique()` returns the picked enum — your renderer reads this to decide whether to run a FXAA/SMAA/TAA post-pass.

Recreate on resize is one call: `sc.Recreate(w, h)`. See step 5.

### `VulkanPipeline` — `VkPipeline` + layout + multisample state

**Why:** the pipeline wraps your shader pair + vertex input into a `VkPipeline`. Picks up `msaaSamples` from the swapchain, `alphaToCoverage` / `sampleRateShading` from `cfg.pipeline` or `cfg.aa`. `shaders` is a `VCK::ShaderSet` (vertex + fragment SPIR-V blobs); `vertexInput` is a `VCK::VertexInput` (bindings + attributes). See [`docs/Core-API.md`](Core-API) for the constructors.

### `VulkanCommand` — command pool + one primary per frame-in-flight

**Why:** VCK pre-allocates one primary command buffer per frame-in-flight slot, so you never call `vkAllocateCommandBuffers` in the hot path. Access via `cmd.PrimaryCmd(frameIndex)`.

### `VulkanSync` — image-available / render-finished / in-flight fence per frame

**Why:** the three synchronisation objects every Vulkan program needs, pre-created per frame slot. `sync.ImageAvailable(i)` / `RenderFinished(i)` / `InFlight(i)` return the `VkSemaphore` / `VkFence`.

---

## 4. Expansion + execution

```cpp
VCK::VulkanFramebufferSet fb;
fb.Initialize(dev, sc, pipe);          // one framebuffer per swapchain image

VCK::FrameScheduler        sched;
VCK::FrameScheduler::Config scfg;
scfg.policy = VCK::FramePolicy::Pipelined;   // Pipelined | Lockstep | AsyncMax
sched.Initialize(dev, cmd, sync, scfg);
```

**Why `VulkanFramebufferSet`:** one `VkFramebuffer` per swapchain image view, pointing at `pipe.GetRenderPass()`. Required for every `vkCmdBeginRenderPass` call.

**Why `FrameScheduler`:** optional. If you want to drive the frame loop yourself, skip it — every example in `[1]-[3]` does. If you want VCK to handle the semaphore / fence dance + backpressure + pipelining policy automatically, opt in: examples `[4]-[9]` use it.

`FramePolicy`:
- `Lockstep` — CPU waits for the previous frame's GPU work to finish before starting the next. Safest, slowest.
- `Pipelined` — CPU runs ahead by `framesInFlight` frames. Default.
- `AsyncMax` — CPU runs ahead as far as `BackpressureGovernor` allows. Nondeterministic; explicit opt-in only.

---

## 5. Per-frame loop

```cpp
while (!window.ShouldClose()) {
    window.PollEvents();
    if (window.IsMinimized()) { window.WaitEvents(); continue; }

    VCK::HandleLiveResize(window, dev, sc, fb, pipe);     // 720p ↔ 4K, one call

    VCK::Frame& f = sched.BeginFrame();

    uint32_t imageIndex = 0;
    vkAcquireNextImageKHR(dev.GetDevice(), sc.GetSwapchain(),
                          UINT64_MAX, f.ImageAvailable(),
                          VK_NULL_HANDLE, &imageIndex);

    // vkCmdBeginRenderPass(f.PrimaryCmd(), &rpInfo, VK_SUBPASS_CONTENTS_INLINE);
    // vkCmdBindPipeline(f.PrimaryCmd(), VK_PIPELINE_BIND_POINT_GRAPHICS, pipe.GetPipeline());
    // vkCmdDraw(f.PrimaryCmd(), ...);
    // vkCmdEndRenderPass(f.PrimaryCmd());

    f.QueueGraphics();           // submit on graphics queue with image-avail + render-done
    sched.EndFrame();

    VkPresentInfoKHR p{ VK_STRUCTURE_TYPE_PRESENT_INFO_KHR };
    VkSemaphore    rd = f.RenderFinished();
    VkSwapchainKHR sw = sc.GetSwapchain();
    p.waitSemaphoreCount = 1;  p.pWaitSemaphores = &rd;
    p.swapchainCount     = 1;  p.pSwapchains    = &sw;
    p.pImageIndices      = &imageIndex;
    vkQueuePresentKHR(dev.GetGraphicsQueue(), &p);
}
```

### `PollEvents` + `IsMinimized`

**Why:** GLFW needs events pumped every frame or the window stops responding. When minimised, your framebuffer is 0×0 — you can't render to it. `WaitEvents()` blocks cheaply until the user unminimises.

### `HandleLiveResize`

**Why:** **this is VCK's live-resize pipeline**. `Window` has registered an OS resize callback inside `Create()` that sets an internal `WasResized()` flag whenever the OS posts a size change. `HandleLiveResize` checks that flag; on the next frame iteration it does `vkDeviceWaitIdle` + `sc.Recreate(w, h)` + `fb.Recreate(pipe)` and clears the latch. **Any resize — 720p → 4K, DPI change, snap-to-side — just works.**

Two overloads in expansion:
- `HandleLiveResize(window, dev, sc, fb, pipe)` — base.
- `HandleLiveResize(window, dev, sc, fb, pipe, depth)` — rebuilds a `VulkanDepthBuffer` too.

Two overloads in execution (when you're driving the `FrameScheduler` + `DebugTimeline`):
- `HandleLiveResize(window, dev, sc, fb, pipe, timeline)` — emits a CPU span on the timeline so resizes show up in your dump.
- `HandleLiveResize(window, dev, sc, fb, pipe, depth, timeline)` — the same but with depth.

### `BeginFrame` / `EndFrame`

**Why:** `BeginFrame()` picks the next frame slot, waits on its `InFlight` fence if necessary, resets + begins its primary command buffer, and returns a `VCK::Frame&`. That handle gives you the semaphores + fence + primary command buffer for this frame. `EndFrame()` closes the command buffer and submits according to policy.

### `vkAcquireNextImageKHR` + `vkQueuePresentKHR`

**Why:** VCK deliberately **doesn't** wrap these. Presentation is where Vulkan exposes its scheduling semantics most visibly — swapping it for a one-liner would hide things you need to see. You always call these yourself, using the semaphores VCK handed you.

---

## 6. Shutdown

```cpp
vkDeviceWaitIdle(dev.GetDevice());   // wait for in-flight frames

sched.Shutdown();
fb.Shutdown();
sync.Shutdown(); cmd.Shutdown();
pipe.Shutdown();
sc.Shutdown(); dev.Shutdown(); ctx.Shutdown();
window.Destroy();
```

**Why:** exact reverse of init. Expansion (`fb`) and execution (`sched`) go **before** the core objects they reference. Core goes in LIFO order of Initialize. Window last.

`vkDeviceWaitIdle` at the top of shutdown is the one place where blocking the CPU on the GPU is idiomatic — you can't destroy a `VkPipeline` while a frame referencing it is still in flight.

---

## Next steps

- **[Examples](Examples)** — the nine runnable examples and what each one adds. `HelloExample` is `[4]` on the menu.
- **[Execution Layer](Execution-Layer)** — `FrameScheduler` in depth, `JobGraph` for CPU tasks, `DebugTimeline` for observability.
- **[VMM](VMM)** — when you outgrow raw `VulkanBuffer` / `VulkanImage` and want persistent / transient / staging lifetimes.
- **[Design](Design)** — 22 rules that explain *why* every decision above looks the way it does.
