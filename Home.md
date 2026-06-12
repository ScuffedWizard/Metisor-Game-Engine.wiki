Metisor Engine Wiki
Welcome to the official technical documentation for the Metisor Engine, a high-performance, ultra-lightweight native Vulkan path-tracing engine framework built from scratch in C++.

1. Architectural Overview
Metisor is engineered for developers who demand uncompromised hardware execution, strict memory control, and minimal binary footprint. By explicitly rejecting managed runtime environments, garbage collection, and heavy abstraction layers ("Microsoft Slop"), the engine preserves maximum cache locality and keeps execution latency to a minimum.

Core Philosophy
Zero Dependencies: Statically bound down to a tight ~1.2MB executable footprint.

Direct Pipeline Communication: Immediate, sub-millisecond Vulkan swapchain handshakes.

Manual Resource Control: Every byte allocated on the CPU or GPU is manually pooled, tracked, and deallocated exactly when required.

2. Core Subsystems
🛠️ Vulkan Path-Tracing Renderer
The rendering pipeline bypasses standard high-level scene graphs to talk directly to the GPU hardware.

Optimized hardware-level geometry and backface culling math.

Explicit command buffer management designed to minimize synchronization overhead and maximize asynchronous compute execution.

Structured for a direct upgrade path into pure Vulkan Compute pipelines and inline x86-64 Assembly.

📦 The Asset Environment System
Metisor handles resources via a virtualized tracking system to decouple file-system logic from the hardware rendering code.

Asset Mapping: Managed via a centralized local configuration file (ASSETENVIRONMENT).

Zero-Bloat I/O: Utilizes a lightweight, non-allocating memory structure to stream .gltf geometry and textures straight into GPU-allocated memory buffers.

Isolation: The renderer never queries disk paths directly; it requests data indices from the Asset Manager, keeping file-system overhead out of the render loop.

🔄 Integrated Native Win32 Auto-Updater
The engine deployment lifecycle is fully automated via an independent, lightweight background utility (MetisorUpdater.exe) built entirely on native Windows APIs and shipped directly inside the official release packages.

WinINet Network Layer: Communicates natively with the GitHub REST API without external curl dependencies.

Zero-Bloat Parser: Extracts browser download URLs using explicit string slicing, avoiding heavy external JSON libraries.

OS-Native Extraction: Leverages the Windows COM Shell (IShellDispatch) to perform multi-threaded zip extraction natively.

3. Legal & Compliance Framework
Metisor is proprietary software distributed under a strict End User License Agreement (EULA).

Governing Law & Jurisdiction
Pursuant to the terms set forth in the engine's license, this software, its source architecture, and any legal actions, claims, or disputes arising from its execution or distribution are governed exclusively by the laws of Flanders, Belgium.

Any legal proceedings must be initiated and settled solely within the competent courts of the jurisdiction of Flanders. Execution of the engine binary constitutes full, legally binding agreement to these terms.

For further integration steps, hardware requirements, or performance profiling benchmarks, please refer to the official Metisor Engine Website.