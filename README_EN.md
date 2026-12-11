# LVCHUNWEI

[中文](./README.md) ｜ **English**

> C++ graphics programmer — a cross-platform RHI, and a rendering-focused engine.

**C++ Graphics Programmer** · Rendering / Engine / Low-level

---

**Working on**

- **Magic-RHI** — A cross-platform RHI: one interface, two backends (D3D12 / Vulkan), each loaded at runtime as a separate module (`.dll` / `.so`). Shaders are compiled through DXC to both DXIL and SPIR-V; renders on Windows and Linux. ~18k lines of C++, MIT.

- **MagicToonEngine** — An engine project built for rendering verification: libclang-driven reflection code generation, a four-stage Python build pipeline, and a severity-ranked defect list closed one item at a time.

**Other work**

- **PLFW** — Window / input / event library, trimmed and reworked from GLFW 3.5.1
- **WebCpuGL** — A DX11-style software rasterizer running in the browser, with multi-worker parallel rasterization
- **VersionCalculation** — Single-file, zero-dependency Go tool that derives version numbers from Git history

**The goal** A high-performance engine with switchable rendering backends: rendering-first, yet able to carry full game logic — not just a rendering demo.

`C++` `D3D12` `Vulkan` `HLSL / SPIR-V` `CMake` `Ninja` `Python` `Go` `Linux / WSL`

Happy to talk — just open an issue.