# Independent Technical Learning Roadmap

- Requested: 2026-11-28.
- Duration: 12 weeks.
- Daily availability supplied: 2–3 hours.
- Highest priorities: CUDA, cybersecurity, AI / ML.
- Learning style: theory -> implementation -> project.
- This roadmap was requested separately from university coursework.

## Priority order

1. CUDA / GPU programming
2. Cybersecurity
3. AI / ML

Graphics programming remains a long-term track, but was not one of the three top priorities for this specific 12-week plan.

## Design constraints

- Start from the owner's actual C/C++, DSA, Linux, Python, ML, graphics, and CUDA exposure.
- Do not teach all tracks as if the owner has zero programming experience.
- Security starts at beginner level, despite prior systems/programming knowledge.
- Keep Python assumptions modest.
- Use the laptop's CUDA-capable NVIDIA GPU as a potential local learning resource, but verify CUDA driver/toolkit compatibility before prescribing installation commands.
- Use theory, then implementation, then a project.
- 2–3 hours daily is the available time, not a requirement to overload every day.
- No fixed sleep-schedule optimization was requested.

## Known progress at planning time

- CUDA: studied vector addition and indexing via `blockIdx.x * blockDim.x + threadIdx.x`, including bounds checks.
- Cybersecurity: beginner; interested in pwn, RE, and pentesting.
- AI / ML: has a C++ neural-network learning project and introductory NumPy / pandas / scikit-learn experience.
- Computer graphics: basic OpenGL / Raylib; long-term renderer and ray-tracer goals.

## Suggested structure for the 12 weeks

Treat the following as a planning scaffold, not a claim that each phase was completed.

### Weeks 1–4: Foundations

- CUDA: execution model, grids / blocks / threads, memory hierarchy, synchronization, error checking, and profiling basics.
- Cybersecurity: Linux and process fundamentals, binary formats, debugging, memory layout, and safe lab setup.
- AI / ML: linear algebra, tensors / matrices, loss functions, gradients, backpropagation, and evaluation basics.

### Weeks 5–8: Implementation

- CUDA: memory transfers, memory coalescing, shared memory, synchronization, and simple parallel algorithms.
- Cybersecurity: introductory reverse engineering and memory-corruption concepts in intentionally vulnerable local labs; basic authorized web testing concepts.
- AI / ML: improve the C++ NN library, validate numerical operations, train simple models, and compare against a known baseline.

### Weeks 9–12: Projects and evaluation

- CUDA: implement and benchmark matrix multiplication; compare variants and document hardware / correctness / performance.
- Cybersecurity: complete a small set of authorized reversing / exploitation / web-security labs and produce concise write-ups.
- AI / ML: complete a reproducible model experiment with data handling, metrics, validation, and error analysis.

## Project quality expectations

A project is not complete just because it compiles. Require:
- A clear problem statement
- Reproducible build / run instructions
- Correctness checks
- Tests or validation cases
- Performance measurements where relevant
- Honest limitations and next steps
- A readable README

## Status

The owner requested the plan. This file preserves the goals and a structured scaffold; do not infer that the roadmap was executed or completed.
