# Guides · Flat Plane

## What you'll build

A textured ground plane built from `Primitives::Plane`, with UV tiling so the texture repeats over a large surface instead of stretching.

## Prerequisites

- [Guides · Shaders](Guides-Shaders) — pipeline + a sampler descriptor set.
- [Guides · Scene](Guides-Scene) — at least one `SceneObject` already drawing.

## The why

You always need ground. `Primitives::Plane(width, height)` produces an XZ-plane (Y up) centred at the origin: 4 vertices, 6 indices, normals `{0, 1, 0}`, UVs `{0..1}`. For a 100m floor with a 1m tile texture, scale up the geometry and multiply UVs by 100 so the sampler repeats instead of stretching.

## Code

```cpp
#include "VCK.h"
using namespace VCK;

Primitives::Mesh cpu = Primitives::Plane(100.0f, 100.0f);

// UV tiling: repeat the texture every 1m of plane.
const float kTilesPerMeter = 1.0f;
for (Vec2& uv : cpu.uvs)
{
    uv.x *= 100.0f * kTilesPerMeter;
    uv.y *= 100.0f * kTilesPerMeter;
}

// Pack interleaved {position, normal, uv} for the shader.
struct V { Vec3 p; Vec3 n; Vec2 uv; };
static_assert(sizeof(V) == 32, "tightly packed");

std::vector<V> verts(cpu.positions.size());
for (std::size_t i = 0; i < verts.size(); ++i)
    verts[i] = { cpu.positions[i], cpu.normals[i], cpu.uvs[i] };

VulkanMesh ground;
ground.Upload(device, command,
              verts.data(),
              static_cast<VkDeviceSize>(sizeof(V) * verts.size()),
              static_cast<uint32_t>(verts.size()),
              cpu.indices.data(),
              static_cast<uint32_t>(cpu.indices.size()));
```

`Primitives::Mesh` is `{positions, normals, uvs, indices}` — three flat arrays plus an index list. VCK never owns it (rule 22); pack it however your shader wants.

### Sampler that actually tiles

A texture sampled with the default `VulkanSampler::Create(device)` uses `VK_SAMPLER_ADDRESS_MODE_REPEAT` — UV values outside `[0, 1]` wrap. That's what you want here. If you want clamp-to-edge instead (decals, UI quads), build a custom sampler:

```cpp
// Default sampler is REPEAT + LINEAR; use it as-is for the ground.
VulkanTexture tile;
tile.CreateFromPixels(device, command, pixels, w, h);
```

`VulkanTexture::GetSampler()` and `GetImageView()` plug straight into a `VK_DESCRIPTOR_TYPE_COMBINED_IMAGE_SAMPLER` descriptor write — same pattern shown in [Guides · Shaders](Guides-Shaders).

### Place it under the scene

```cpp
SceneObject groundObj;
groundObj.transform = Translate({0, 0, 0});   // already centred at origin
// (move it down by half a unit if your characters stand at y = 0)

scene.push_back(std::move(groundObj));
```

The plane mesh stays a single draw call regardless of scale — you're not subdividing it. UV tiling is what makes the texture look detailed; the geometry itself is two triangles.

## Why not subdivide?

Vertex normals are constant on a flat plane, so subdivision adds zero shading detail. If you need the plane to be displaced (waves, terrain), subdivide enough that displacement has resolution to work with — but for a flat ground with a tiling material, two triangles is correct.

## What's next

- [Guides · Capsule](Guides-Capsule) — a character-shaped collider mesh to walk on it
- [Guides · Step & Jump](Guides-Step-Jump) — hook gravity + jumping to a ground check
