# Metisor Engine Wiki

Welcome to the official technical documentation for **Metisor Engine** — a high-performance native game engine built for developers who need modern rendering technology without sacrificing control, scalability, or runtime efficiency.

Metisor combines a lightweight native architecture with a modern GPU-driven rendering stack designed around contemporary hardware.

The engine is developed from the ground up in C++ and is built with a strong focus on performance, visual quality, and efficient hardware utilization.

---

# 1. Engine Architecture

Metisor is built as a native C++ engine with a performance-oriented architecture designed to minimize unnecessary runtime overhead.

The engine is designed around several principles:

* **Native execution**
* **GPU-driven workloads**
* **Explicit resource management**
* **Low runtime overhead**
* **Scalable rendering**
* **Modern graphics APIs**
* **Minimal unnecessary abstraction**

Metisor does not depend on a managed runtime or garbage-collected execution environment.

Its architecture is designed to give the engine extensive control over the underlying hardware while keeping that complexity away from the developer.

---

# 2. Rendering

Metisor features a modern rendering architecture capable of supporting multiple rendering techniques within the same engine.

The renderer is designed for both real-time performance and high visual fidelity.

Supported and experimental technologies include:

* Hardware-accelerated ray tracing
* Physically based path tracing
* ReSTIR-based rendering
* Progressive rendering
* Adaptive sampling
* Advanced temporal and spatial reconstruction
* GPU compute
* Dynamic level of detail
* Hybrid rendering
* Radiance-based rendering techniques

Metisor's rendering architecture is designed to evolve with modern GPU hardware rather than being constrained by a single traditional rendering pipeline.

## Path Tracing

Metisor includes a physically based path-tracing renderer designed for demanding lighting workloads.

The renderer supports advanced global illumination, reflections, multiple light bounces, progressive accumulation, and modern sampling techniques.

The system is designed to make high-quality path-traced rendering practical across a broad range of hardware.

## ReSTIR

Metisor integrates modern **ReSTIR** rendering techniques for significantly more efficient sampling and light transport.

The engine is designed to support multiple sampling strategies and dynamically adapt rendering workloads to the scene.

ReSTIR technologies can be combined with other Metisor rendering systems to reduce the computational cost of complex lighting while maintaining high visual quality.

## Hybrid Rendering

Metisor is also capable of combining multiple rendering techniques within a single frame.

Expensive rendering operations can be selectively applied where they provide the greatest visual benefit, while less expensive techniques handle areas where full-quality computation is unnecessary.

This allows Metisor to scale rendering complexity according to the requirements of the scene.

---

# 3. GPU Architecture

Metisor is designed around modern GPU architectures.

The engine uses GPU compute and graphics workloads extensively to maximize available parallel processing resources.

Rendering systems are designed to minimize unnecessary CPU involvement and make efficient use of GPU execution.

Metisor's architecture is particularly suited to hardware with substantial parallel compute capabilities, including modern integrated and discrete GPUs.

---

# 4. Geometry & Acceleration

Metisor includes advanced GPU-oriented geometry processing and acceleration systems.

These systems are designed to efficiently manage large scenes while maintaining interactive rendering performance.

Features include:

* Hardware-accelerated ray traversal
* GPU-based scene acceleration
* Advanced spatial hierarchies
* Dynamic geometry processing
* Automated visibility optimization
* Backface and primitive culling
* Runtime geometry simplification
* Multi-level detail systems

The underlying implementation is proprietary.

Metisor abstracts these systems from the developer so applications can use advanced rendering capabilities without directly managing their internal implementation.

---

# 5. Level of Detail

Metisor provides an advanced multi-level-of-detail system designed to automatically reduce rendering complexity where appropriate.

The system can dynamically transition between increasingly optimized representations of scene geometry.

LOD technologies can include:

* Progressive mesh reduction
* Geometric simplification
* Voxel representations
* Impostors
* Billboard representations

The objective is to maintain visual quality while reducing unnecessary geometry, shading, and memory costs.

---

# 6. Asset System

Metisor provides a centralized asset environment for managing engine resources.

The system is designed to separate asset management from the renderer, allowing applications to work with engine resources without directly managing their underlying storage and GPU representation.

Supported workflows include modern scene and geometry formats such as **glTF**.

The asset pipeline is designed for efficient loading, processing, and GPU resource management while minimizing unnecessary runtime overhead.

---

# 7. Shader Technology

Metisor uses a modern shader pipeline designed around contemporary GPU architectures.

The engine supports optimized shader workflows and is designed to allow rendering systems to take advantage of low-level GPU capabilities.

Metisor's shader technology is continuously developed alongside the rendering architecture.

The implementation of the engine's shader and rendering systems is proprietary.

---

# 8. Graphics APIs

Metisor is being developed with a modern graphics abstraction capable of supporting multiple graphics APIs.

The primary graphics backend is currently **Vulkan**, with the architecture designed to accommodate additional APIs.

This allows Metisor's higher-level rendering technology to remain independent from a single graphics ecosystem.

---

# 9. Windows Platform

Metisor currently provides a native Windows platform implementation.

The engine integrates directly with the Windows operating system rather than requiring a large external platform framework.

Native platform integration is used throughout the engine where it provides meaningful performance or control advantages.

---

# 10. Native Updater

Metisor includes a dedicated native update system.

The updater is distributed alongside official releases and can retrieve new engine versions through the project's release infrastructure.

The update system is designed to remain lightweight and independent from the main engine runtime.

---

# 11. Performance

Performance is a fundamental design objective of Metisor.

The engine is designed to minimize unnecessary CPU overhead, reduce redundant work, and make extensive use of GPU parallelism.

Metisor prioritizes:

* High GPU utilization
* Low CPU overhead
* Efficient memory usage
* Low synchronization overhead
* Scalable rendering workloads
* Small runtime components
* Predictable resource management

The exact performance characteristics of a project depend on its hardware, scene complexity, rendering configuration, and selected engine features.

---

# 12. Technology Direction

Metisor is actively developed around emerging rendering techniques and modern GPU capabilities.

Areas of ongoing development include:

* Advanced path tracing
* ReSTIR rendering
* Hybrid rendering
* Radiance-based techniques
* GPU-driven scene processing
* Advanced geometry systems
* Multi-API rendering
* Next-generation LOD
* High-performance compute workloads

The engine's architecture is intentionally designed to accommodate new rendering techniques without requiring applications to be rewritten around each individual technology.

---

# 13. Closed-Source Technology

Metisor is proprietary, closed-source software.

Its internal rendering algorithms, engine architecture, optimization techniques, resource-management systems, and implementation details are not publicly distributed.

This documentation therefore focuses on **what Metisor provides**, rather than exposing the internal implementation used to provide it.

The engine's proprietary technology is continuously developed and optimized as part of the Metisor project.

---

# 14. Licensing

Metisor is distributed under its proprietary End User License Agreement (EULA).

The EULA defines the permitted use, distribution restrictions, intellectual-property provisions, and other legal terms applicable to the software.

For the authoritative legal terms, refer to the EULA included with the applicable Metisor release.

---

# 15. Documentation Status

Metisor is under active development.

Features and technologies described in this documentation may vary between engine versions, platforms, and releases.

Some technologies may be experimental or under active development before becoming generally available.

For current releases, announcements, system requirements, and additional information, visit the official Metisor website.
