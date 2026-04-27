# Core API

The thinnest layer. Wraps the Vulkan handles every renderer needs: instance, device, swapchain, pipeline, command pool, sync primitives. Plus `VCK::Window` (GLFW facade) and the `VCKMath` types used everywhere downstream.

Header source of truth: [`layers/core/`](https://github.com/vKexterPLv/Vulkan-Core-Kit/tree/VCK/layers/core).

## Init order

```
Window → Context → Device → Swapchain → Pipeline → Command → Sync
```

Shutdown in strict reverse. Each class destroys only what it created (rule 2). Expansion / VMM / scheduler resources go between Sync and the user code, and shut down before Sync.

---

## `Config`

Single struct passed to every `Initialize`. Each sub-struct only matters for its corresponding class — `Window` ignores `cfg.swapchain`, `VulkanCommand` reads `cfg.sync.framesInFlight`, etc.

```cpp
struct VCK::Config
{
    bool debug = false;

    struct ContextCfg {
        std::string              appName                  = "VCK App";
        bool                     enableValidation         = true;
        std::vector<const char*> extraInstanceLayers;
        std::vector<const char*> extraInstanceExtensions;
    } context;

    struct DeviceCfg {
        bool                     preferDiscreteGpu            = true;
        std::vector<const char*> extraDeviceExtensions;
        bool                     enableTimelineSemaphores     = true;
        bool                     enableDedicatedComputeQueue  = true;
        bool                     enableDedicatedTransferQueue = true;
        bool                     enableBindless               = false;
    } device;

    struct RenderingCfg {
        RenderingMode            mode = RenderingMode::Classic;
    } rendering;

    struct SwapchainCfg {
        PresentMode              presentMode   = PresentMode::Mailbox;
        uint32_t                 imageCount    = 0;
        VkFormat                 surfaceFormat = VK_FORMAT_UNDEFINED;
        VkSampleCountFlagBits    msaaSamples   = MSAA_AUTO;
        VkFormat                 depthFormat   = VK_FORMAT_UNDEFINED;
    } swapchain;

    struct SyncCfg {
        uint32_t                 framesInFlight = 2;
    } sync;

    struct AACfg {
        AATechnique              technique             = AATechnique::Auto;
        bool                     alphaToCoverage       = false;
        bool                     sampleRateShading     = false;
        float                    minSampleShading      = 0.2f;
        bool                     forwardRenderer       = true;
        bool                     supportsMotionVectors = false;
    } aa;
};
```

`cfg.debug` gates `Info` only — `Notice`, `Warn`, and `Error` always print (rule 14). `enableTimelineSemaphores`, `enableDedicatedComputeQueue`, and `enableDedicatedTransferQueue` default to `true` but fall back gracefully when the device doesn't expose them; the fallback is logged via `VCKLog::Notice`. `MSAA_AUTO` runs the 5-step detector at `Initialize` time — pin any `VK_SAMPLE_COUNT_*_BIT` to disable it. Full knob documentation: [Understanding cfg](Understanding-cfg).

---

## `VCK::Window`

What it owns: a `GLFWwindow*`, the resize / refresh callbacks, and the platform's required instance extensions list. One-shot GLFW init runs the first time `Create` is called.

```cpp
VCK::Window window;

VCK::WindowCreateInfo wci;
wci.width     = 1280;
wci.height    = 720;
wci.title     = "My App";
wci.resizable = true;
window.Create(wci);

window.SetWindowRefreshCallback([]() { /* redraw on resize / expose */ });
```

Accessors: `GetWidth()`, `GetHeight()`, `GetFramebufferSize(w, h)`, `IsMinimized()`, `WasResized()` / `ClearResized()`, `ShouldClose()`, `PollEvents()`, `WaitEvents()`. The required instance extensions are pulled by `VulkanContext` automatically; you don't have to list them.

Shutdown: `window.Destroy()` — last in the chain.

---

## `VulkanContext`

What it owns: `VkInstance`, `VkDebugUtilsMessengerEXT` (when validation is enabled), and `VkSurfaceKHR`. Discovery of required surface extensions happens via the `Window`.

```cpp
VulkanContext context;
context.Initialize(window, "My App");          // appName form
// or:
context.Initialize(window, cfg);               // full Config{}
```

Accessors: `GetInstance()`, `GetSurface()`, `IsValidationEnabled()`, `GetEnabledExtensions()`. The Windows-only `Initialize(HWND, ...)` overload is kept for legacy code (`VCK_PLATFORM_WINDOWS`).

Shutdown: `context.Shutdown()` — destroys surface, debug messenger, instance in the right order.

---

## `VulkanDevice`

What it owns: `VkPhysicalDevice` (selected, not destroyed), `VkDevice`, the queue handles, and the `VmaAllocator`. Discovers `QueueFamilyIndices` and decides which silent extensions to enable.

```cpp
VulkanDevice device;
device.Initialize(context);          // defaults
// or:
device.Initialize(context, cfg);     // full Config{}
```

Accessors:

```cpp
VkDevice         vkdev   = device.GetDevice();
VkPhysicalDevice phys    = device.GetPhysicalDevice();
VkQueue          gfx     = device.GetGraphicsQueue();
VkQueue          present = device.GetPresentQueue();
VkQueue          comp    = device.GetComputeQueue();    // aliases gfx if no dedicated family
VkQueue          xfer    = device.GetTransferQueue();   // aliases gfx if no dedicated family
VmaAllocator     vma     = device.GetAllocator();

bool             timeline = device.HasTimelineSemaphores();
const QueueFamilyIndices& qfi = device.GetQueueFamilyIndices();
```

`HasDedicatedCompute()` / `HasDedicatedTransfer()` on the `QueueFamilyIndices` tell you whether the dedicated accessor returned a real queue or aliased graphics. Always check `HasTimelineSemaphores()` before constructing a `TimelineSemaphore` — the execution layer does this for you, but custom code has to.

Shutdown: `device.Shutdown()` — destroys the VMA allocator, then the logical device.

---

## `VulkanSwapchain`

What it owns: `VkSwapchainKHR`, the swapchain images, MSAA colour attachment + view (when MSAA is on), the resolved AA technique. Recreation lives here.

```cpp
VulkanSwapchain swapchain;
swapchain.Initialize(device, context, window.GetWidth(), window.GetHeight());
// or with cfg:
swapchain.Initialize(device, context, w, h, cfg);
```

Accessors:

```cpp
VkSwapchainKHR     sc      = swapchain.GetSwapchain();
VkFormat           format  = swapchain.GetImageFormat();
VkExtent2D         extent  = swapchain.GetExtent();
uint32_t           count   = swapchain.GetImageCount();

bool                       msaa    = swapchain.HasMSAA();
VkSampleCountFlagBits      samples = swapchain.GetMSAASamples();
VkFormat                   depth   = swapchain.GetPreferredDepthFormat();
AATechnique                aa      = swapchain.GetAATechnique();
```

Recreation:

```cpp
swapchain.Recreate(newWidth, newHeight);                       // does its own vkDeviceWaitIdle
swapchain.Recreate(newWidth, newHeight, /*drainedExternally=*/true); // skips the wait when the caller already drained
```

`HandleLiveResize` in the expansion layer drives this for you. The scheduler-aware overload calls `FrameScheduler::DrainInFlight()` and passes `drainedExternally = true`, which keeps independent compute / transfer queues moving (rule 4).

Shutdown: `swapchain.Shutdown()` — destroys image views, MSAA attachment, swapchain.

---

## `VulkanPipeline`

What it owns: `VkRenderPass`, `VkPipelineLayout`, `VkPipeline`. Single colour attachment matching the swapchain by default; depth is added by `VulkanDepthBuffer` + the corresponding pipeline overload.

```cpp
VulkanPipeline::ShaderInfo shaders;
shaders.VertexSpirv   = LoadSpv("./assets/shader.vert.spv");
shaders.FragmentSpirv = LoadSpv("./assets/shader.frag.spv");

VulkanPipeline::VertexInputInfo vi;
vi.Bindings   = { /* VkVertexInputBindingDescription   */ };
vi.Attributes = { /* VkVertexInputAttributeDescription */ };

VulkanPipeline::Config pcfg;
pcfg.cullMode             = VK_CULL_MODE_BACK_BIT;
pcfg.frontFace            = VK_FRONT_FACE_COUNTER_CLOCKWISE;
pcfg.descriptorSetLayouts = { setLayout0, setLayout1 };
pcfg.pushConstantRanges   = { pc.Range(VK_SHADER_STAGE_VERTEX_BIT) };

VulkanPipeline pipeline;
pipeline.Initialize(device, swapchain, shaders, vi, pcfg);
```

Four `Initialize` overloads: with / without `Config`, and a swapchain-driven variant vs an explicit-format / explicit-samples variant. The swapchain variant is preferred — it pulls colour format and MSAA sample count from `cfg.swapchain.msaaSamples`.

Accessors: `GetPipeline()`, `GetPipelineLayout()`, `GetRenderPass()`. All three are escape hatches (rule 9) — record any draws you want with them and skip every helper VCK ships.

`Config` knobs (excerpt — see [`VulkanPipeline.h`](https://github.com/vKexterPLv/Vulkan-Core-Kit/blob/VCK/layers/core/VulkanPipeline.h) for the full struct):

| Knob | Default | Effect |
|---|---|---|
| `topology` | `TRIANGLE_LIST` | Primitive assembly mode |
| `polygonMode` | `FILL` | Wireframe / point modes for debug |
| `cullMode` | `BACK_BIT` | None / front / back |
| `frontFace` | `COUNTER_CLOCKWISE` | Winding |
| `blendEnable` | `true` | Alpha blend src_alpha / 1-src_alpha |
| `descriptorSetLayouts` | `{}` | Borrowed handles for the layout |
| `pushConstantRanges` | `{}` | Borrowed ranges for the layout |
| `alphaToCoverage` | `false` | A2C for foliage / fences (samples > 1) |
| `sampleRateShading` | `false` | Per-sample fragment shader (samples > 1) |

Shutdown: `pipeline.Shutdown()` — destroys pipeline, layout, render pass.

---

## `VulkanCommand`

What it owns: one `VkCommandPool` and `MAX_FRAMES_IN_FLIGHT` primary command buffers. Optional secondary command buffer allocator.

```cpp
VulkanCommand command;
command.Initialize(device);
// or:
command.Initialize(device, cfg);
```

Per-frame primaries (`scheduler.BeginFrame()` does this for you when used):

```cpp
command.BeginRecording(frameIndex);
// vkCmd* against command.GetCommandBuffer(frameIndex)
command.EndRecording(frameIndex);
```

Accessors: `GetCommandBuffer(frameIndex)`, `GetCommandPool()`, `GetFramesInFlight()`.

Secondaries:

```cpp
VkCommandBuffer sec = command.AllocateSecondary();
command.BeginSecondary(sec, /*VkCommandBufferInheritanceInfo*/ inh, /*extraFlags=*/0);
// record draws ...
command.EndSecondary(sec);
// later: vkCmdExecuteCommands(primary, 1, &sec);
command.FreeSecondary(sec);
```

Shutdown: `command.Shutdown()` — frees command buffers, destroys pool.

---

## `VulkanSync`

What it owns: per-frame semaphores (`imageAvailable`, `renderFinished`) and a per-frame `VkFence` (`inFlight`). All fences are pre-signalled.

```cpp
VulkanSync sync;
sync.Initialize(device);
// or:
sync.Initialize(device, cfg);
```

Per-frame accessors:

```cpp
VkSemaphore acq    = sync.GetImageAvailableSemaphore(frameIndex);
VkSemaphore done   = sync.GetRenderFinishedSemaphore(frameIndex);
VkFence     fence  = sync.GetInFlightFence(frameIndex);

uint32_t cur       = sync.GetCurrentFrameIndex();
uint32_t inflight  = sync.GetFramesInFlight();
sync.AdvanceFrame();
```

When you drive frames manually (no `FrameScheduler`), advance the slot yourself: `sync.AdvanceFrame()` after every present.

Shutdown: `sync.Shutdown()` — destroys semaphores + fences.

---

## `VCKMath` (free functions + types)

Lives in [`layers/expansion/VCKMath.h`](https://github.com/vKexterPLv/Vulkan-Core-Kit/blob/VCK/layers/expansion/VCKMath.h) but is used by every layer.

Types: `Vec2`, `Vec3`, `Vec4` (struct of floats), `Mat4` (`float m[16]` column-major; `At(row, col)` accessor — never `m[row][col]`).

Free helpers:

```cpp
Mat4 Identity();
Mat4 Translate(const Vec3& t);
Mat4 Rotate   (const Vec3& axis, float radians);
Mat4 Scale    (const Vec3& s);

Mat4 LookAt   (const Vec3& eye, const Vec3& target, const Vec3& up);
Mat4 Perspective(float fovYRadians, float aspect, float zNear, float zFar);
Mat4 Orthographic(float left, float right, float bottom, float top, float zNear, float zFar);

Vec3 Normalize(const Vec3& v);
float Dot     (const Vec3& a, const Vec3& b);
Vec3  Cross   (const Vec3& a, const Vec3& b);
float Radians (float degrees);
```

Right-handed convention. `LookAt` writes `-f` into row 2; `Perspective` negates z into w. A target one unit ahead of `eye` (toward `-Z`) lands at view-space `z = -1` — asserted in the test harness (rule 14).

---

## Logging

`VCKLog` lives in [`layers/core/VulkanHelpers.h`](https://github.com/vKexterPLv/Vulkan-Core-Kit/blob/VCK/layers/core/VulkanHelpers.h):

```cpp
VCKLog::Info  ("MySubsystem", "loaded N items");   // gated by cfg.debug
VCKLog::Notice("MySubsystem", "extension X enabled");
VCKLog::Warn  ("MySubsystem", "fallback path triggered");
VCKLog::Error ("MySubsystem", "vkXxx failed: VK_ERROR_OUT_OF_DEVICE_MEMORY");
```

Only `Info` is gated by `cfg.debug`. `Notice` / `Warn` / `Error` always print — including in shipping builds — because if something genuinely went wrong, silence is wrong (rule 14).

`VK_CHECK(expr)` wraps a `VkResult`-returning call and routes non-`VK_SUCCESS` to `VCKLog::Error` with the function name + the result enum string.

---

## What's next

- [Expansion API](Expansion-API) — meshes, textures, depth, descriptors
- [Execution Layer](Execution-Layer) — `FrameScheduler` and the submission seam
- [Understanding cfg](Understanding-cfg) — every behavioural knob
