# Guides · Shaders

## What you'll build

A textured pipeline with a per-frame UBO, a sampled image, and a `mat4` push constant — using `VertexLayout`, `PushConstants`, and the descriptor helpers instead of raw Vulkan structs.

## Prerequisites

- [Your First App](Your-First-App) — you have a working `pipeline.Initialize`.
- [Understanding cfg](Understanding-cfg) — you know what `cfg` does.

## The why

Raw `VkVertexInputBindingDescription` + `VkVertexInputAttributeDescription` arrays are fine for a triangle. They get noisy fast as soon as you have position + normal + uv + tangent. `VertexLayout` is a one-liner builder that emits both arrays. `PushConstants` is the same idea for `vkCmdPushConstants` — declare slots by name, set them by name, apply with one call.

VCK never hides the underlying Vulkan structs. `VertexLayout::Binding(0)` returns a real `VkVertexInputBindingDescription`. `PushConstants::Range(...)` returns a real `VkPushConstantRange`. Use them; pass them; ignore the helpers when you'd rather not.

## Compile the SPIR-V

VCK doesn't compile shaders. Use the `glslangValidator` from the Vulkan SDK; the build scripts call it for you when you set up `add_custom_command(... DEPENDS shader.vert OUTPUT shader.vert.spv ...)`. From a shell:

```bash
glslangValidator -V model.vert -o model.vert.spv
glslangValidator -V model.frag -o model.frag.spv
```

The pipeline expects a `std::vector<uint32_t>` per stage. Read the `.spv` files into one yourself — see `LoadSpv` in [`HelloExample/App.cpp`](https://github.com/vKexterPLv/Vulkan-Core-Kit/blob/VCK/example/HelloExample/App.cpp).

## Code

```cpp
#include "VCK.h"
using namespace VCK;

// 1. Vertex with position + normal + uv ----------------------------------
struct Vertex {
    Vec3 position;
    Vec3 normal;
    Vec2 uv;
};
static_assert(sizeof(Vertex) == 32, "tightly packed");

VertexLayout vlayout;
vlayout.Add("position", VertexAttrType::Vec3)
       .Add("normal",   VertexAttrType::Vec3)
       .Add("uv",       VertexAttrType::Vec2);

VulkanPipeline::VertexInputInfo vertexInput;
vertexInput.Bindings   = { vlayout.Binding(0) };
vertexInput.Attributes = vlayout.Attributes(0);

// 2. Push constants: one mat4 (the model matrix) -------------------------
PushConstants pc;
pc.Declare("model", PushConstType::Mat4);

VulkanPipeline::Config pcfg;
pcfg.pushConstantRanges = { pc.Range(VK_SHADER_STAGE_VERTEX_BIT) };
pcfg.cullMode           = VK_CULL_MODE_BACK_BIT;
pcfg.frontFace          = VK_FRONT_FACE_COUNTER_CLOCKWISE;

// 3. Descriptor layout: set 0 / binding 0 = UBO, set 1 / binding 0 = sampler
VkDescriptorSetLayout set0 = VulkanDescriptorLayoutBuilder{}
    .Add(0, VK_DESCRIPTOR_TYPE_UNIFORM_BUFFER, VK_SHADER_STAGE_VERTEX_BIT)
    .Build(device);
VkDescriptorSetLayout set1 = VulkanDescriptorLayoutBuilder{}
    .Add(0, VK_DESCRIPTOR_TYPE_COMBINED_IMAGE_SAMPLER, VK_SHADER_STAGE_FRAGMENT_BIT)
    .Build(device);

pcfg.descriptorSetLayouts = { set0, set1 };

// 4. Build the pipeline --------------------------------------------------
VulkanPipeline::ShaderInfo shaders;
shaders.VertexSpirv   = LoadSpv("./assets/model.vert.spv");
shaders.FragmentSpirv = LoadSpv("./assets/model.frag.spv");

VulkanPipeline pipeline;
pipeline.Initialize(device, swapchain, shaders, vertexInput, pcfg);
```

`pipeline.Initialize(device, swapchain, ...)` pulls colour format + MSAA samples from the swapchain. Pass a `VulkanPipeline::Config` to tweak culling, blending, and (here) wire push constants + descriptor set layouts.

`VulkanDescriptorLayoutBuilder` returns a raw `VkDescriptorSetLayout`. You own it — destroy with `vkDestroyDescriptorSetLayout` at shutdown.

### UBO and sampler

```cpp
struct CameraUBO {
    Mat4 view;
    Mat4 proj;
};

VulkanDescriptorPool ubopool;
ubopool.Initialize(device, set0, VK_DESCRIPTOR_TYPE_UNIFORM_BUFFER);

VulkanUniformSet<CameraUBO> camera;
camera.Initialize(device, ubopool, /*binding=*/0);

// A texture and the descriptor that references it
VulkanTexture albedo;
albedo.CreateFromPixels(device, command, pixels, w, h);

VulkanDescriptorAllocator imgalloc;
imgalloc.Initialize(device, /*maxSets=*/1,
    {{ VK_DESCRIPTOR_TYPE_COMBINED_IMAGE_SAMPLER, 1 }});
VkDescriptorSet imageSet = imgalloc.Allocate(set1);

VkDescriptorImageInfo info{};
info.imageLayout = VK_IMAGE_LAYOUT_SHADER_READ_ONLY_OPTIMAL;
info.imageView   = albedo.GetImageView();
info.sampler     = albedo.GetSampler();

VkWriteDescriptorSet w{};
w.sType           = VK_STRUCTURE_TYPE_WRITE_DESCRIPTOR_SET;
w.dstSet          = imageSet;
w.dstBinding      = 0;
w.descriptorCount = 1;
w.descriptorType  = VK_DESCRIPTOR_TYPE_COMBINED_IMAGE_SAMPLER;
w.pImageInfo      = &info;
vkUpdateDescriptorSets(device.GetDevice(), 1, &w, 0, nullptr);
```

`VulkanUniformSet<T>` owns one `VulkanBuffer` per frame slot and points the descriptor sets from `VulkanDescriptorPool` at them on `Initialize`. `Write(frameIndex, data)` is a memcpy into the persistently-mapped UBO.

`VulkanTexture::CreateFromPixels` takes raw `R8G8B8A8` pixels and uploads them through a `VulkanOneTimeCommand` — staging, `vkCmdCopyBufferToImage`, layout transition, submit, wait. You don't see it.

### Per-frame draw

```cpp
Frame& f = scheduler.BeginFrame();

CameraUBO cam{};
cam.view = LookAt(eye, target, {0, 1, 0});
cam.proj = Perspective(Radians(60.0f), aspect, 0.1f, 100.0f);
// f.Slot() is the authoritative frame index when using FrameScheduler
camera.Write(f.Slot(), cam);

vkCmdBindPipeline(f.PrimaryCmd(), VK_PIPELINE_BIND_POINT_GRAPHICS, pipeline.GetPipeline());

VkDescriptorSet sets[] = {
    camera.GetSet(f.Slot()),
    imageSet,
};
vkCmdBindDescriptorSets(f.PrimaryCmd(), VK_PIPELINE_BIND_POINT_GRAPHICS,
                        pipeline.GetPipelineLayout(), 0, 2, sets, 0, nullptr);

pc.Set("model", model);
pc.Apply(f.PrimaryCmd(), pipeline.GetPipelineLayout(), VK_SHADER_STAGE_VERTEX_BIT);

mesh.RecordDraw(f.PrimaryCmd());
```

`pc.Apply(cb, layout, stages)` is one `vkCmdPushConstants` covering the whole declared block. `Set` is a memcpy by name — no hashing on the hot path, no `std::any`, no reflection.

## VCKMath

Right-handed. Mat4 storage is `float m[16]` column-major; access via `At(row, col)` (not `m[col][row]`). Free helpers in [`layers/expansion/VCKMath.h`](https://github.com/vKexterPLv/Vulkan-Core-Kit/blob/VCK/layers/expansion/VCKMath.h):

```cpp
Mat4 m = Identity();
Mat4 t = Translate({0, 1, 0});
Mat4 r = Rotate({0, 1, 0}, Radians(90.0f));
Mat4 s = Scale({1, 2, 1});

Mat4 v = LookAt({2, 1, 2}, {0, 0, 0}, {0, 1, 0});           // camera looks down -Z
Mat4 p = Perspective(Radians(60.0f), aspect, 0.1f, 100.0f); // negates z into w

Vec3 dir = Normalize({1, 1, 0});
float d  = Dot(a, b);
Vec3 c   = Cross(a, b);

Mat4 mvp = p * v * (t * r * s);
```

Right-handed convention: `LookAt` writes `-f` into the third row, `Perspective` negates z into w. A target one unit ahead at world `(0, 0, -1)` lands at view-space `z = -1` (rule 14: this is asserted in the test harness).

## Shutdown order

Strictly reverse:

```cpp
imgalloc.Shutdown();
albedo.Shutdown();
camera.Shutdown();
ubopool.Shutdown();

vkDestroyDescriptorSetLayout(device.GetDevice(), set1, nullptr);
vkDestroyDescriptorSetLayout(device.GetDevice(), set0, nullptr);

pipeline.Shutdown();
// ... rest of init order, reversed
```

## What's next

- [Guides · Scene](Guides-Scene) — multiple meshes sharing one pipeline
- [Expansion API](Expansion-API) — every helper class, with signatures
