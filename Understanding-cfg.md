# Understanding `cfg`

`cfg` is the contract. Every behavioural difference VCK can express lives here. Nothing that changes rendering behaviour is hardcoded silently — if it's not in `cfg`, it's not a user choice (rule 24).

Default `Config{}` is a reliable V6: sane settings, validation in debug, MSAA picked from VRAM. Touch knobs to turn it into a V8: dedicated queues, timeline semaphores, bindless descriptors, MSAA pinned, present mode forced. Same engine; everything off costs zero.

## The struct

```cpp
struct VCK::Config
{
    bool debug = false;          // gates Info-level only; Notice/Warn/Error always print

    struct ContextCfg {
        std::string              appName                  = "VCK App";
        bool                     enableValidation         = true;
        std::vector<const char*> extraInstanceLayers;
        std::vector<const char*> extraInstanceExtensions;
    } context;

    struct DeviceCfg {
        bool                     preferDiscreteGpu            = true;
        std::vector<const char*> extraDeviceExtensions;
        QueuePreference          queuePreference              = QueuePreference::GraphicsOnly;
        bool                     enableTimelineSemaphores     = true;
        bool                     enableDedicatedComputeQueue  = true;
        bool                     enableDedicatedTransferQueue = true;
        bool                     enableBindless               = false;
    } device;

    struct RenderingCfg {
        RenderingMode            mode                         = RenderingMode::Classic;
    } rendering;

    struct SwapchainCfg {
        PresentMode              presentMode                  = PresentMode::Mailbox;
        uint32_t                 imageCount                   = 0;          // 0 → minImageCount + 1
        VkFormat                 surfaceFormat                = VK_FORMAT_UNDEFINED;
        VkSampleCountFlagBits    msaaSamples                  = MSAA_AUTO;
        VkFormat                 depthFormat                  = VK_FORMAT_UNDEFINED;
    } swapchain;

    struct SyncCfg {
        uint32_t                 framesInFlight               = 2;          // clamped to MAX_FRAMES_IN_FLIGHT
    } sync;

    struct AACfg {
        AATechnique              technique                    = AATechnique::Auto;
        bool                     alphaToCoverage              = false;
        bool                     sampleRateShading            = false;
        float                    minSampleShading             = 0.2f;
        bool                     forwardRenderer              = true;
        bool                     supportsMotionVectors        = false;
    } aa;
};
```

Source: [`layers/core/VulkanHelpers.h`](https://github.com/vKexterPLv/Vulkan-Core-Kit/blob/VCK/layers/core/VulkanHelpers.h).

## How to pass it

Every `Initialize` has a no-arg overload (uses `Config{}`) and an overload that takes a `const Config&`. Pass once, share a const reference everywhere:

```cpp
VCK::Config cfg;
cfg.debug                          = true;
cfg.swapchain.presentMode          = PresentMode::Fifo;
cfg.swapchain.msaaSamples          = VK_SAMPLE_COUNT_4_BIT;
cfg.device.enableBindless          = true;
cfg.aa.technique                   = AATechnique::MSAA_A2C;

context.Initialize(window, cfg);
device.Initialize(context, cfg);
swapchain.Initialize(device, context, w, h, cfg);
sync.Initialize(device, cfg);
// ...
```

If you don't pass a `Config`, you get the defaults. Nothing changes silently when you upgrade VCK; every default is documented here.

## Knob by knob

### `debug`

Gates `Level::Info` lines only. `Notice`, `Warn`, `Error` always print regardless. The intent: when something goes sideways you still see why, even in a "release" build that left `cfg.debug = false`.

Validation layer enable is independent — `cfg.context.enableValidation` controls that. The library will load validation layers if available even without `debug`; the `debug` flag controls how chatty VCK's own log is.

### `context.appName`

Goes into `VkApplicationInfo::pApplicationName`. Drivers and external profiling tools (RenderDoc, Nsight) display this. Set it to your app name; the default `"VCK App"` is correct only for the examples.

### `context.enableValidation`

`true` (default) installs `VK_LAYER_KHRONOS_validation` and a debug messenger. Drops automatically if the layer isn't installed (logs a `Warn`). Turn off in shipping builds — validation costs ~20% on the CPU side.

### `context.extraInstanceLayers` / `context.extraInstanceExtensions`

Pass-through to `vkCreateInstance`. Use for `VK_LAYER_LUNARG_api_dump`, `VK_LAYER_LUNARG_screenshot`, profiler injectors, or any extension VCK doesn't bundle. VCK does not validate the contents — if the driver rejects them you'll see the error through `VKLog::Error`.

### `device.preferDiscreteGpu`

Default `true`. When `false`, picks the first physical device that satisfies the queue requirements regardless of type (handy for laptops where you want the integrated GPU explicitly).

### `device.extraDeviceExtensions`

Same pass-through model as instance extensions. VCK already bundles `VK_KHR_swapchain` + the silent-bundle extensions (`VK_KHR_synchronization2`, `VK_KHR_buffer_device_address`, `VK_EXT_memory_budget`, `VK_KHR_device_fault`, `VK_KHR_present_wait` / `VK_KHR_present_id`). Add anything specific to your renderer (raytracing, mesh shaders, etc.) here.

### `device.queuePreference`

```cpp
enum class QueuePreference {
    GraphicsOnly,           // single graphics+present queue (default)
    GraphicsAndCompute,     // graphics queue + dedicated compute queue when available
    GraphicsAndTransfer,    // graphics queue + dedicated transfer queue when available
    All                     // graphics + dedicated compute + dedicated transfer
};
```

When the driver doesn't expose a dedicated family for what you asked, `GetComputeQueue()` / `GetTransferQueue()` aliases the graphics queue. `device.HasDedicatedCompute()` / `HasDedicatedTransfer()` tell you which case you're in. The `QueueSet` in the execution layer abstracts both cases (rule 9).

### `device.enableTimelineSemaphores`

Default `true`. Enables `VK_KHR_timeline_semaphore` when the device exposes it. Check at runtime: `device.HasTimelineSemaphores()`. If true, `FrameScheduler` with `cfg.enableTimeline = true` uses one timeline semaphore for retirement instead of N binary fences. `TimelineSemaphore` and `DependencyToken` need this too.

### `device.enableDedicatedComputeQueue` / `enableDedicatedTransferQueue`

Default `true`. Try to grab a dedicated family from the driver. The fallback to the graphics queue is automatic and logged via `VCKLog::Notice`.

### `device.enableBindless`

Default `false`. When `true`, enables `VK_EXT_descriptor_indexing` plus the related features (`descriptorBindingPartiallyBound`, `runtimeDescriptorArray`). Stage-1 surface only — feature is enabled, the bindless descriptor helpers ship in v0.4. Works today if you're managing the descriptor sets yourself.

### `rendering.mode`

```cpp
enum class RenderingMode {
    Classic,    // VkRenderPass + VkFramebuffer (default; v0.3 behaviour)
    Dynamic,    // VK_KHR_dynamic_rendering, codepath in v0.4
};
```

`Dynamic` enables the extension and emits a Notice; the actual `vkCmdBeginRendering` codepath ships in v0.4. Set it on a v0.3 build to log feature availability today; switch when v0.4 lands.

### `swapchain.presentMode`

```cpp
enum class PresentMode {
    Auto,             // Mailbox if supported, else FIFO
    Fifo,             // VK_PRESENT_MODE_FIFO_KHR             - vsync, always supported
    Mailbox,          // VK_PRESENT_MODE_MAILBOX_KHR          - low-latency triple-buffer (default)
    Immediate,        // VK_PRESENT_MODE_IMMEDIATE_KHR        - tears, uncapped
    FifoLatestReady,  // VK_PRESENT_MODE_FIFO_LATEST_READY_EXT
                      //   vsync + always shows newest ready frame; falls back to FIFO with a Notice
};
```

`Mailbox` is the default because it's what almost every game wants. `FifoLatestReady` is the new low-latency vsync mode — uses the extension when available (logged), drops to FIFO when not.

### `swapchain.imageCount`

`0` (default) → `minImageCount + 1`, which on most drivers is 3. Set explicitly to pin to N images. Driver may clamp to `maxImageCount`.

### `swapchain.surfaceFormat`

`VK_FORMAT_UNDEFINED` (default) → preference list (`VK_FORMAT_B8G8R8A8_SRGB`, `VK_FORMAT_R8G8B8A8_SRGB`, then anything the surface supports). Set explicitly to a `VkFormat` to pin.

### `swapchain.msaaSamples`

`MSAA_AUTO` (default) → `DetectRecommendedMSAA(physicalDevice)`:

```
LOW   tier  (integrated / discrete <=  3 GB heap)  → 1x
MID   tier  (discrete             <=  8 GB heap)   → 4x
HIGH  tier  (discrete             >   8 GB heap)   → 8x
```

Pin with any real `VK_SAMPLE_COUNT_*_BIT`. The chosen value is logged. `swapchain.HasMSAA()` returns true when the resolved value is anything other than 1x.

### `swapchain.depthFormat`

`VK_FORMAT_UNDEFINED` (default) → first supported of `D32_SFLOAT`, `D32_SFLOAT_S8_UINT`, `D24_UNORM_S8_UINT`. Used by `VulkanDepthBuffer`.

### `sync.framesInFlight`

Default `2`. Hard-clamped to `MAX_FRAMES_IN_FLIGHT` (compile-time). Pipelined doublebuffering (the standard) wants 2; AsyncMax can use up to `MAX_FRAMES_IN_FLIGHT`. Lockstep ignores this — it serialises on every frame anyway.

### `aa.technique`

Auto-detected at swapchain init when set to `AATechnique::Auto`. Pin with `MSAA`, `MSAA_A2C`, `SampleRate`, `FXAA`, `SMAA_1x`, `SMAA_T2x`, `TAA`, `TAAU`, or `Off`.

VCK implements `MSAA`, `MSAA_A2C`, `SampleRate` (sample-based) directly in the pipeline. The post-process techniques (`FXAA`, `SMAA*`, `TAA*`) are reported via `swapchain.GetAATechnique()` — your render code runs the actual shader pass. Rule 16: VCK doesn't ship engine assumptions about post-process pipelines.

### `aa.alphaToCoverage` / `sampleRateShading` / `minSampleShading`

Forwarded into `VulkanPipeline::Config` when applicable. A2C improves alpha-tested geometry (foliage, fences). Sample-rate shading evaluates the fragment shader per-sample instead of per-pixel — better interior AA, costs ~Nx fragment work where N is sample count.

### `aa.forwardRenderer` / `aa.supportsMotionVectors`

Hints used by `DetectRecommendedAA`. Forward + no motion vectors picks `MSAA`. Deferred or motion-vector-equipped picks `TAA` / `TAAU`. Override by setting `aa.technique` directly.

## Defaults at a glance

| Knob | Default | When you should change it |
|---|---|---|
| `debug` | `false` | Set `true` while iterating; flip back for shipping |
| `context.enableValidation` | `true` | Set `false` in shipping; the perf cost is real |
| `device.preferDiscreteGpu` | `true` | Set `false` to force iGPU on laptops |
| `device.queuePreference` | `GraphicsOnly` | `All` if you actually use compute / async transfer |
| `device.enableTimelineSemaphores` | `true` | Almost never. Leave on |
| `device.enableBindless` | `false` | Turn on when v0.4 bindless helpers ship |
| `rendering.mode` | `Classic` | Set `Dynamic` when v0.4 codepath ships |
| `swapchain.presentMode` | `Mailbox` | `Fifo` for power-saving, `Immediate` for benchmarking |
| `swapchain.msaaSamples` | `MSAA_AUTO` | Pin to a value when you don't want VRAM-tier guessing |
| `sync.framesInFlight` | `2` | `3` if you want more CPU-ahead room with `AsyncMax` |
| `aa.technique` | `Auto` | Pin when you've decided which post-process you'll run |

## What's next

- [Core API](Core-API) — what each `Initialize` actually creates
- [Execution Layer](Execution-Layer) — `FrameScheduler::Config` is a separate, narrower struct
- [Design](Design) — rule 24 in detail
