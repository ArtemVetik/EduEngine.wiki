# EduEngine Architecture

This is an abstract diagram of the **EduEngine**. The engine is designed with a modular architecture to ensure flexibility, code reusability, and ease of extension.

![Imgur](https://i.imgur.com/MEIxdN4l.jpg)

## Overview

### _For detailed information on each module, please refer to the corresponding pages in the wiki._

---

The engine is predominantly implemented in C++, with the **GameplayFramework** module developed in C#. This design facilitates the integration of custom scripts written in C#. C++/CLI modules are employed to establish a connection between C# and C++ code.

### Rendering
The engine utilizes **DirectX 12** for rendering graphics. The rendering subsystem is divided into three main modules:
- **Graphics.Heaps**: Manages the logic associated with `D3D12DescriptorHeap` management and provides custom memory allocators.
- **Graphics**: Offers a comprehensive API for efficient interaction with DirectX 12 features.
- **RenderEngine**: Abstracts the rendering implementation by exposing interfaces that decouple the underlying graphics system from higher-level functionality.

### Physics
The **PhysX** module abstracts the **PhysX SDK** implementation and provides a user-friendly API for seamless integration into gameplay scripts.

### Input
The input system is based on the **Direct Input** library, facilitating keyboard and mouse input handling.

### GameplayFramework
The **GameplayFramework** module employs a **GameObjects** and **Components** architecture, offering a structured approach to defining and managing gameplay elements.

### Editor
The editor is developed using the **IMGUI.NET** and **IMGUIZMO.NET** libraries, providing a robust and efficient interface for the creation and management of game content.
