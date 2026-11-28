# Graphics Programming — Real-Time Pipeline, Renderer, and Ray Tracer

- Type: independent technical curriculum.
- Prompt author: Claude, according to the owner.
- Record type: structured summary, not verbatim original.

## Starting level

- Can use basic OpenGL and Raylib to make games.
- Strong in C/C++ and data structures.
- Learning GPU programming and has explored Rust.
- Raylib and OpenGL experience are introductory / basic, not advanced.

## Goal

Progress from using graphics APIs to understanding the complete real-time graphics pipeline, its mathematics, and the underlying GPU execution model, with long-term goals of building:
1. A renderer
2. A ray tracer

## Mentoring expectations

- Teach the graphics pipeline in a coherent order.
- Explain the mathematical foundations: vectors, matrices, coordinate spaces, transformations, projections, and geometry.
- Explain how vertex data moves through the pipeline and how shaders transform / shade geometry.
- Cover rasterization, depth, interpolation, lighting, materials, textures, and relevant GPU concepts.
- Teach GLSL incrementally and explain shader inputs, outputs, and coordinate conventions.
- Distinguish API usage from graphics concepts.
- Use C++ and the owner's existing Raylib / OpenGL background as practical anchors.
- Progress toward implementing a renderer, then a ray tracer, without skipping fundamentals.

## Learning sequence

Theory and mathematics -> small isolated rendering experiments -> implementation -> larger renderer / ray-tracing project.

## Source

Claude-authored graphics programming prompt supplied by the owner in November 2026. Original exact prompt wording was not preserved in this summary.
