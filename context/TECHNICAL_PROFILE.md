# Technical Profile

> Skill levels are approximate snapshots from prior discussions. They are not certifications and should be reassessed when a task depends on exact proficiency.

## Languages

| Technology | Recorded level / context |
|---|---|
| C | Used in systems and low-level learning |
| C++ | Well-intermediate; strongest general-purpose programming language |
| Python | Basic to super-basic; actively used for introductory ML/data tasks |
| Rust | Explored; not yet established as a primary language |
| Kotlin | Used in an Android project |
| Dart / Flutter | Used in a Flutter application |
| GLSL | Learning shader programming |
| SQL | Familiarity from DBMS study; exact practical proficiency unverified |

## Core computer science

- Data structures and algorithms in C++.
- Has implemented linked-list-based stacks and queues.
- Learning two-pointer patterns until the underlying reasoning is comfortable.
- Interested in algorithm analysis, complexity, and implementation without relying on STL when explicitly practicing fundamentals.
- Computer organization and architecture topics include 8086/80386DX, flags, paging, ARM, and microcontrollers.
- Database management, operating systems, and cybersecurity are current or planned learning areas.

## AI / data / computer vision

- C++ neural-network library work: matrix operations, activations, loss functions, dense layers, backpropagation, and an Iris example.
- Basic exposure to NumPy, pandas, and scikit-learn.
- OpenCV basics / learning.
- ML lab work included a reported R² of 0.9246 on approximately 1,032 rows; dataset, target, split, and evaluation details are not preserved here. Do not present this metric as a general model-performance claim.
- Interested in CPU-first, from-scratch AI implementations and understanding the math and mechanics rather than only using high-level frameworks.

## Graphics and game development

- Basic OpenGL and raylib experience.
- Raylib is at a basic level; do not describe it as advanced.
- Has made a few games and explored basic game development.
- Learning the real-time graphics pipeline, graphics mathematics, GLSL, rendering, and ray tracing.
- Godot: beginner.
- Wants to progress toward building a renderer and a ray tracer.

## GPU / parallel computing

- Learning CUDA C/C++.
- Has studied vector-add kernel indexing:
  `blockIdx.x * blockDim.x + threadIdx.x`, with bounds checking against `n`.
- Concepts under study include blocks, threads, atomics, mutexes, and parallel execution.
- Matrix multiplication is the planned first substantial CUDA project.
- Prefers CPU-first understanding where appropriate, then GPU implementation and benchmarking.

## Developer environment

Last detailed environment snapshot: November 2026. Re-check before giving environment-specific commands.

- OS: Arch Linux, with Windows and Kali Linux also present in a triple-boot setup.
- Window manager / compositor: Hyprland; a migration toward Caelestia was being explored.
- Terminal: kitty.
- Shell: bash.
- Editor / font context: JetBrains Mono was used in the terminal.
- Display snapshot: eDP-1, 1920x1080 at 144 Hz, scale 1.5.
- Hardware snapshot: Intel Core i7-13620H, approximately 23 GiB RAM, NVIDIA RTX 5050 Laptop GPU with 8 GiB VRAM, plus Intel integrated graphics.
- Linux graphics stack and quickshell version mismatch were noted as a blocker during desktop customization. Current status is unknown.

## Engineering habits and constraints

- Strong preference for understanding low-level mechanics.
- C++-first for systems, algorithms, and performance-oriented projects.
- CPU-first approach for foundational AI / ML and then GPU acceleration.
- Avoid introducing large dependencies without a clear need.
- For learning tasks, explain the concept before presenting implementation when requested.
- When code is requested, keep examples usable, commented where beneficial, and aligned with the user's current level.
- Never describe a library, project, or language as mastered based on a short experiment.

## Maintenance

Update this file only when the user confirms a material change or a new level is clearly demonstrated. Add a date to volatile machine and tool details.
