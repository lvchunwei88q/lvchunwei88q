# LVCHUNWEI

> C++ graphics programmer — cross-platform RHI and a rendering-focused engine.

**C++ 图形程序员**・渲染 / 引擎 / 底层



***

**正在做**



* **Magic-RHI** —— 跨平台 RHI，同一套接口下挂 D3D12 / Vulkan 两个后端，运行时按模块加载（`.dll` / `.so`）；着色器走 DXC 出 DXIL 与 SPIR-V，Windows 和 Linux 都能出画。约 1.8 万行 C++，MIT。

* **MagicToonEngine** —— 以渲染验证为目的的引擎工程：libclang 驱动的反射代码生成、Python 四阶段构建流水线、按严重度逐条闭环的分级缺陷清单。

**其他**



* **PLFW** —— 在 GLFW 3.5.1 基础上裁剪改造的窗口 / 输入 / 事件库

* **WebCpuGL** —— 浏览器里跑的 DX11 风格软件光栅器，多 worker 并行光栅化

* **VersionCalculation** —— Go 写的版本号工具，从 Git 历史推导版本，单文件零依赖

**想做成** 一个渲染后端可切换的高性能引擎：渲染优先，同时能撑起完整的游戏逻辑，而不只是渲染 Demo。



***

`C++` `D3D12` `Vulkan` `HLSL / SPIR-V` `CMake` `Ninja` `Python` `Go` `Linux / WSL`

有想聊的，直接开 issue。