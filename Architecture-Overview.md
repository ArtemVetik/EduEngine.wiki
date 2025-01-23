# EduEngine Architecture

This document presents an abstract diagram of **EduEngine**. The engine's architecture is modular, with most of the core functionality implemented in C++. However, the **GameplayFramework**, **Editor**, and **AssetManager** modules are written in C#. The [C++/CLI](https://learn.microsoft.com/en-us/cpp/dotnet/dotnet-programming-with-cpp-cli-visual-cpp) module serves as a bridge between C++ and C# code.

![EduEngine Architecture](https://i.imgur.com/MEIxdN4l.jpg)

## Overview

**_For detailed information on each module, please refer to the corresponding pages in the wiki._**

---

### Rendering
The engine utilizes **[DirectX 12](https://developer.nvidia.com/Directx)** for rendering. The rendering implementation is divided into three modules:

- **Graphics.Heaps**:  
  The core system for managing the lifecycle of **D3D12** resources. It efficiently handles `D3D12DescriptorHeap` using custom allocators. This module is inspired by the architecture of **[Diligent Engine](https://diligentgraphics.com/diligent-engine/architecture/d3d12/)**, with minor modifications.

- **Graphics**:  
  Provides a convenient wrapper around **DirectX 12**, offering a user-friendly API to implement various graphics techniques.

- **RenderEngine**:  
  Abstracts **DirectX 12** from high-level modules. It houses the main rendering loop and implements all graphics techniques used in the engine. Additionally, it provides an API for adding and removing graphical objects and resources.

---

### Physics
This module abstracts the **[Nvidia PhysX SDK](https://github.com/NVIDIA-Omniverse/PhysX)** from high-level modules, implementing fundamental physics components and providing an API for managing their lifecycle.

---

### Input
The input system is based on the **[DirectInput](https://learn.microsoft.com/en-us/previous-versions/windows/desktop/ee418273(v=vs.85))** library. It provides all the necessary APIs for capturing input from the keyboard and mouse. This input is utilized both in the engine's editor and during runtime.

---

### GameplayFramework
This module implements the architecture for **GameObjects** and **Components**, serving as the foundational framework for user scripts. It exposes an extensive API for managing native rendering or physics objects directly from scripts.

---

### Editor
The editor is built using the docked **[IMGUI.NET](https://github.com/ImGuiNET/ImGui.NET)** and **[IMGUIZMO.NET](https://github.com/ImGuiNET/ImGui.NET)** libraries. It provides essential windows such as:

- Asset Browser  
- Hierarchy  
- Property Window  
- Asset Info Window  
- Scene Window

The editor enables users to construct scenes by placing GameObjects, view and edit object properties, attach custom scripts to objects and more. It also allows scenes to be played and tested directly within the editor.

---

### AssetManager
This module manages the database of all assets. It generates `.meta` files for assets, enabling scene references to various assets. The **AssetManager** automatically resolves the addition, deletion, or relocation of assets without losing references. It processes and imports meshes and textures using **[assimp](https://github.com/assimp/assimp)** and **[DDSTextureLoader](https://github.com/microsoft/DirectXTK12/wiki/DDSTextureLoader)**. Scenes and materials using a custom file format.

---

### GameplayInterop
This module connects the core **EduEngine** module (C++) with C# modules. Its primary purpose is to invoke methods such as `Update` and `Render` in C# modules while providing an API to initialize the **Editor**.

---

### EduEngine
The core module where all engine subsystems are initialized. It also contains the main update loop of the engine. Rendering for the **Editor** and **Runtime** occurs asynchronously. The engine can be launched in a simplified mode without loading the Editor's resources by setting the `EDU_NO_EDITOR` flag.
