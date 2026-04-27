# Quick Start

Build VCK and run an example. Five minutes.

## Prerequisites

CMake 3.20+, Ninja, a Vulkan SDK on PATH (`glslangValidator` must be reachable), and a C++17 toolchain. See [Build](Build) for platform-by-platform install commands.

## Clone and build

```bash
git clone https://github.com/vKexterPLv/Vulkan-Core-Kit.git
cd Vulkan-Core-Kit/example
cmake -S . -B build -G Ninja
cmake --build build -j --target examples
```

`build.bat` (Windows) and `build.sh` (Linux/macOS) wrap the same commands behind a numbered menu — `[A]` builds everything, `[T]` runs the test harness, `[1]–[13]` build individual examples. Use the wrappers if you prefer; they dispatch to CMake.

## Run something

```bash
./build/RGBTriangle/RGBTriangle      # raw core, no expansion layer
./build/HelloExample/HelloExample    # FrameScheduler + Primitives::Cube via stb_easy_font text
./build/EasyCubeExample/EasyCubeExample   # peak ergonomic: VertexLayout + PushConstants + Primitives::Cube
```

Examples are ordered low → high VCK assist. `RGBTriangle` is the raw-core path; `EasyCubeExample` is the ergonomic peak. See [Examples](Examples) for the full table.

## What you just ran

The default `Config{}` gave you: validation layers in debug, Mailbox present mode (falls back to FIFO), MSAA auto-detected from VRAM heap, two frames in flight, timeline semaphores enabled when the device exposes `VK_KHR_timeline_semaphore`, dedicated compute and transfer queues when families are available. Every silent extension VCK enabled was logged via `VCKLog::Notice("Device", ...)` — read the console to see exactly what your hardware ran (rule 23).

## Next

- [Your First App](Your-First-App) — line-by-line walkthrough of `HelloExample`
- [Understanding cfg](Understanding-cfg) — every knob you can turn
