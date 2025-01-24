# Graphics.Heaps Module

The **Graphics.Heaps** module is the core of the DirectX 12 rendering system in the engine. This module implements a specialized approach for managing `ID3D12DescriptorHeap`, efficient resource lifecycle management, and effective handling of dynamic resources. Together, these features enhance performance and simplify the development of the engine's rendering system.

This module is heavily inspired by the excellent articles on D3D12 architecture from the [Diligent Engine](https://diligentgraphics.com/diligent-engine/architecture/d3d12/), including the following resources:  
- [Variable-Size Memory Allocations Manager](https://diligentgraphics.com/diligent-engine/architecture/d3d12/variable-size-memory-allocations-manager/)  
- [Managing Descriptor Heaps](https://diligentgraphics.com/diligent-engine/architecture/d3d12/managing-descriptor-heaps/)  
- [Managing Resource Lifetimes](https://diligentgraphics.com/diligent-engine/architecture/d3d12/managing-resource-lifetimes/)  
- [Implementing Dynamic Resources with Direct3D12](https://diligentgraphics.com/2016/04/20/implementing-dynamic-resources-with-direct3d12/)  

However, these articles describe an older implementation of the system. In **EduEngine**, the approach combines insights from the articles and the updated implementation of the Diligent Engine Сore ([GitHub Repository](https://github.com/DiligentGraphics/DiligentCore)), while introducing custom modifications and simplifications.

## Key Features of Graphics.Heaps
_Below is a summary of the module's key features. For in-depth details, refer to the articles linked above._

### Variable Size Memory Allocations Manager
A custom memory allocator designed for managing variable-sized memory blocks within a fixed memory pool.

### Managing Descriptor Heaps
- Efficiently manages `DescriptorHeap` using the `VariableSizeMemoryAllocator`.
- Implements different handling for CPU-only descriptor heaps and shader-visible descriptor heaps.
- For shader-visible descriptor heaps, a single large descriptor heap is created and divided into two regions:
  - **Static Resources Region**: For resources that rarely change.
  - **Dynamic Resources Region**: For frequently updated resources that may change every frame.
- The descriptor heap management system is **thread-safe, efficient, and robust**.

![BigPicture](https://i.imgur.com/oKODWUW.png)

### Managing Resource Lifetimes
- Implements **automatic resource lifetime management** for D3D12 resources.
- Ensures resources are safely released by freeing memory only after the GPU no longer needs them.

### Managing Dynamic Resources
- Provides efficient management for dynamic resources that reside in the upload heap without introducing unnecessary GPU stalls.
- Implements a **ring buffer** to handle dynamic resource lifetimes effectively.

## Unique Features in EduEngine
In **EduEngine**, when a D3D12 resource is released, it is queued on the graphics device, similar to the approach described here:  
[DescriptorHeap Implementation in Diligent Engine](https://github.com/DiligentGraphics/DiligentCore/blob/79648ddda5a22e9180bffa3a6278f02b417209ef/Graphics/GraphicsEngineD3D12/src/DescriptorHeap.cpp#L369-L399).

Additionally, each resource is assigned a `QueueID` during allocation, indicating the queue it resides in. This ID determines the safe point for resource deallocation, ensuring that resources are released only when no longer needed by the GPU.

A concise diagram of the main components of the Graphics.Heaps module:
![Graphics.Heaps](https://i.imgur.com/2VVgccm.jpg)