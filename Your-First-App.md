# Your First App

A line-by-line walk through [`example/HelloExample/App.cpp`](https://github.com/vKexterPLv/Vulkan-Core-Kit/blob/VCK/example/HelloExample/App.cpp). Renders "Hello, World" centred on a dark background, ~250 lines including init.

## What you'll build

A `FrameScheduler`-driven program that loads two SPIR-V shaders, builds a mesh from `stb_easy_font`, and renders it through a resize-aware swapchain.

## Prerequisites

- [Quick Start](Quick-Start) — make sure the repo builds.
- Skim the layer map in [Home](Home).

## The pieces

```cpp
#include "VCK.h"

namespace VCK::HelloExample {

    VCK::Window           window;
    VulkanContext         context;
    VulkanDevice          device;
    VulkanSwapchain       swapchain;
    VulkanPipeline        pipeline;
    VulkanCommand         command;
    VulkanSync            sync;
    VulkanFramebufferSet  framebuffers;
    VulkanMesh            mesh;
    FrameScheduler        scheduler;

    VulkanPipeline::ShaderInfo      shaders;
    VulkanPipeline::VertexInputInfo vertexInput;
}
```

Nine objects. Every one is a class with `Initialize` / `Shutdown`. Order matters; see [Design](Design) rule 3.

## Init

```cpp
void Init()
{
    VCK::WindowCreateInfo wci;
    wci.width     = 1280;
    wci.height    = 720;
    wci.title     = "HelloExample - Hello, World";
    wci.resizable = true;
    window.Create(wci);
    window.SetWindowRefreshCallback(OnWindowRefresh);

    context.Initialize(window, "HelloExample - Hello, World");
    device.Initialize(context);
    swapchain.Initialize(device, context, window.GetWidth(), window.GetHeight());
```

`Window::Create` boots GLFW once. `VulkanContext` builds the `VkInstance` + surface (and the debug messenger when `cfg.context.enableValidation`, default `true` — only kept hot when `cfg.debug` is also true). `VulkanDevice` picks a physical device, creates the logical device, queries queue families, and enables every silent-bundle extension your driver supports. `VulkanSwapchain` picks an image format + present mode + MSAA level.

Everything that gets enabled ends up in the log:

```
Notice [Device] enableTimelineSemaphores=true, supported=yes
Notice [Device] silent extension enabled: VK_KHR_synchronization2
Notice [Swapchain] MSAA: picked 4x (DetectRecommendedMSAA -> MID tier, 6.0 GB heap)
Notice [Swapchain] Present mode: VK_PRESENT_MODE_MAILBOX_KHR
```

R23 — extension transparency. You always know what your machine actually ran.

```cpp
    shaders.VertexSpirv   = LoadSpv("./assets/hello.vert.spv");
    shaders.FragmentSpirv = LoadSpv("./assets/hello.frag.spv");

    vertexInput.Bindings = {{
        .binding   = 0,
        .stride    = sizeof(Vertex),
        .inputRate = VK_VERTEX_INPUT_RATE_VERTEX,
    }};
    vertexInput.Attributes = {
        { .location = 0, .binding = 0, .format = VK_FORMAT_R32G32B32_SFLOAT, .offset = offsetof(Vertex, position) },
        { .location = 1, .binding = 0, .format = VK_FORMAT_R8G8B8A8_UNORM,   .offset = offsetof(Vertex, color)    },
    };

    pipeline.Initialize(device, swapchain, shaders, vertexInput);
```

`ShaderInfo` is two `std::vector<uint32_t>` — load `.spv` files yourself. `VertexInputInfo` is the raw Vulkan struct list. For a higher-level API see [`VertexLayout`](Expansion-API#vertexlayout) (used in `EasyCubeExample`).

`pipeline.Initialize(device, swapchain, ...)` is the preferred overload — it pulls the colour format and MSAA sample count straight from the swapchain. Every subsequent class follows the same pattern: pass references to the things you already built; never own them, never destroy them (rule 2).

```cpp
    command.Initialize(device);
    sync.Initialize(device);
    framebuffers.Initialize(device, swapchain, pipeline);
```

`VulkanCommand` allocates a command pool + per-frame primary command buffers (`MAX_FRAMES_IN_FLIGHT` of them). `VulkanSync` allocates per-frame semaphores + fences, all pre-signalled so the first frame doesn't block. `VulkanFramebufferSet` creates one `VkFramebuffer` per swapchain image bound to the pipeline's render pass.

```cpp
    FrameScheduler::Config cfg;
    cfg.policy         = FramePolicy::Pipelined;
    cfg.enableTimeline = false;
    scheduler.Initialize(device, command, sync, cfg);
```

`FrameScheduler` is opt-in (rule 7 — user owns the frame). It composes on top of `VulkanCommand` + `VulkanSync` + a `QueueSet` + a `GpuSubmissionBatcher`. `Pipelined` (the default) is standard Vulkan double-buffering: CPU may run one frame ahead. See [Execution Layer](Execution-Layer) for `Lockstep` and `AsyncMax`.

`enableTimeline = true` activates a `VK_KHR_timeline_semaphore`-backed retirement counter when the device supports it. Otherwise the per-slot binary fences carry the same role; both paths work.

```cpp
    // build "Hello, World" via stb_easy_font + upload to mesh
    mesh.Upload(device, command,
                vertices.data(), vertices.size() * sizeof(Vertex),
                indices.data(),  static_cast<uint32_t>(indices.size()));
```

`VulkanMesh::Upload` wraps a `VulkanOneTimeCommand` internally — staging buffer, vkCmdCopy, queue submit, wait, free. You don't see staging because you don't have to.

## Frame loop

```cpp
void DrawFrame()
{
    if (window.IsMinimized()) return;

    VCK::HandleLiveResize(window, device, swapchain, framebuffers, pipeline);

    Frame& f = scheduler.BeginFrame();
```

`HandleLiveResize` checks `window.WasResized()`, drains in-flight work, and rebuilds `swapchain` + `framebuffers`. Returns true when a resize actually happened. The scheduler-aware overload (`HandleLiveResize(window, sc, fb, pipe, scheduler)`) uses `scheduler.DrainInFlight()` instead of `vkDeviceWaitIdle` — independent queues keep working (rule 4).

`scheduler.BeginFrame()` waits the slot's in-flight fence (or the timeline value when enabled), resets the slot's command buffer via `command.BeginRecording`, returns a `Frame&` whose accessors expose this slot's per-frame primitives.

```cpp
    uint32_t imageIndex = 0;
    VkResult acq = vkAcquireNextImageKHR(device.GetDevice(), swapchain.GetSwapchain(),
                                         UINT64_MAX, f.ImageAvailable(),
                                         VK_NULL_HANDLE, &imageIndex);
    if (acq == VK_ERROR_OUT_OF_DATE_KHR)
    {
        scheduler.EndFrame();
        return;
    }
```

The scheduler does **not** call `vkAcquireNextImageKHR` or `vkQueuePresentKHR`. Acquire and present have different semaphore semantics from regular submits, so they stay yours (rule 7). `f.ImageAvailable()` is the per-slot acquire semaphore.

`OUT_OF_DATE`: cancel cleanly. `EndFrame()` still has to run so the command buffer is well-formed; the next frame's `HandleLiveResize` rebuilds the swapchain.

```cpp
    VkClearValue clear{};
    clear.color = { {0.06f, 0.07f, 0.09f, 1.0f} };

    VkRenderPassBeginInfo rp{};
    rp.sType             = VK_STRUCTURE_TYPE_RENDER_PASS_BEGIN_INFO;
    rp.renderPass        = pipeline.GetRenderPass();
    rp.framebuffer       = framebuffers.Get(imageIndex);
    rp.renderArea.extent = swapchain.GetExtent();
    rp.clearValueCount   = 1;
    rp.pClearValues      = &clear;
    vkCmdBeginRenderPass(f.PrimaryCmd(), &rp, VK_SUBPASS_CONTENTS_INLINE);

    VkViewport vp{};
    vp.width    = static_cast<float>(swapchain.GetExtent().width);
    vp.height   = static_cast<float>(swapchain.GetExtent().height);
    vp.maxDepth = 1.0f;
    vkCmdSetViewport(f.PrimaryCmd(), 0, 1, &vp);

    VkRect2D scissor{};
    scissor.extent = swapchain.GetExtent();
    vkCmdSetScissor(f.PrimaryCmd(), 0, 1, &scissor);

    vkCmdBindPipeline(f.PrimaryCmd(), VK_PIPELINE_BIND_POINT_GRAPHICS, pipeline.GetPipeline());
    mesh.RecordDraw(f.PrimaryCmd());

    vkCmdEndRenderPass(f.PrimaryCmd());
```

This is just Vulkan. `f.PrimaryCmd()` is the slot's primary command buffer; `pipeline.GetRenderPass()` and `pipeline.GetPipeline()` are the escape hatches (rule 9). `mesh.RecordDraw(cb)` binds the vertex / index buffers and issues the indexed draw.

Viewport and scissor are dynamic state — set them every frame so the live-resize path doesn't have to rebuild the pipeline.

```cpp
    GpuSubmissionBatcher::SubmitInfo si;
    si.waitSem   = f.ImageAvailable();
    si.waitStage = VK_PIPELINE_STAGE_COLOR_ATTACHMENT_OUTPUT_BIT;
    si.signalSem = f.RenderFinished();
    f.Submissions().QueueGraphics(f.PrimaryCmd(), si);

    scheduler.EndFrame();
```

The batcher is the seam where N draw / dispatch buffers collapse into one `vkQueueSubmit`. `f.Submissions().QueueGraphics(cmd, info)` adds an entry; `scheduler.EndFrame()` flushes everything queued during the frame. `f.QueueGraphics()` (no args) is shorthand that wires the slot's own `ImageAvailable` / `RenderFinished` for the common single-cmd case.

```cpp
    VkSemaphore    signalSem = f.RenderFinished();
    VkSwapchainKHR sc        = swapchain.GetSwapchain();

    VkPresentInfoKHR present{};
    present.sType              = VK_STRUCTURE_TYPE_PRESENT_INFO_KHR;
    present.waitSemaphoreCount = 1;
    present.pWaitSemaphores    = &signalSem;
    present.swapchainCount     = 1;
    present.pSwapchains        = &sc;
    present.pImageIndices      = &imageIndex;

    vkQueuePresentKHR(device.GetPresentQueue(), &present);
}
```

Present yourself. The scheduler can't — it doesn't know what swapchain the user is presenting to, or whether you want one swapchain or several.

## Shutdown

```cpp
void Shutdown()
{
    vkDeviceWaitIdle(device.GetDevice());

    scheduler.Shutdown();

    mesh.Shutdown();
    framebuffers.Shutdown();

    sync.Shutdown();
    command.Shutdown();
    pipeline.Shutdown();
    swapchain.Shutdown();
    device.Shutdown();
    context.Shutdown();

    window.Destroy();
}
```

This is the one place `vkDeviceWaitIdle` is correct (rule 4). After it returns, no GPU work references any object you're about to destroy.

Then strict reverse-of-init order. `scheduler` first (it borrows `command` + `sync`). Then expansion objects (`mesh`, `framebuffers`) before the core they depend on. Core in reverse: `sync` → `command` → `pipeline` → `swapchain` → `device` → `context`. Window last.

Skip a step and validation layers will tell you in detail.

## What's next

- [Understanding cfg](Understanding-cfg) — every knob the default `Config{}` defaulted for you
- [Guides · Shaders](Guides-Shaders) — `VertexLayout`, `PushConstants`, descriptor sets
- [Guides · Scene](Guides-Scene) — multiple meshes, SceneObject pattern
- [Execution Layer](Execution-Layer) — `Pipelined` vs `Lockstep` vs `AsyncMax`
