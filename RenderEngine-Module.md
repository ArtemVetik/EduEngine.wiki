# Render Engine Module

> [!NOTE]
> This page is not yet fully completed and will be expanded over time.

The **RenderEngine** module implements all the graphical techniques used in the engine. It is responsible for creating, storing, and deleting all graphical resources. Additionally, **RenderEngine** manages window creation for both the **Runtime** and the **Editor**: in **EduEngine**, separate WinAPI windows are created for the Runtime and the Editor.

Furthermore, this module aims to abstract the **DirectX 12 API** from high-level modules using interfaces. In theory, a different graphics API could be integrated simply by implementing the appropriate interfaces.

## Table of Contents

1. [Runtime and Editor Windows](#runtime-and-editor-windows)
2. [DirectX 12 API Abstraction](#directx-12-api-abstraction)
3. [Render Objects and Material System](#render-objects-and-material-system)
4. [Runtime Render Engine](#runtime-render-engine)
5. [Editor Render Engine](#editor-render-engine)
6. [Debug Renderer System](#debug-renderer-system)
7. [Graphics Techniques](#graphics-techniques)

---

## Runtime and Editor Windows

In **EduEngine**, separate resources and even distinct **SwapChains** with their own windows are created for both the Editor and Runtime. The **Editor** and **Runtime** render asynchronously in different windows. As a result, the scene window (the **RuntimeWindow**) is a separate **WinAPI** window with its own rendering logic, just like the **EditorWindow**.

The core idea behind this implementation is that the **RuntimeWindow** is a child of the **EditorWindow**. To control the position and size of the Runtime window within the editor, the WinAPI function [`SetWindowPos`](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-setwindowpos) is used. However, this approach presents a challenge: we want editor windows to be able to render over the scene window, but if the scene window is a child of the editor window, achieving this becomes problematic.

To overcome this limitation, **EduEngine** employs a clever trick: the editor window is actually rendered on top of its child window but remains **transparent**, ensuring that it does not obscure the runtime window. This allows **ImGui** windows to be rendered on top of the runtime window without issue. However, leaving the editor window fully transparent would result in unwanted visual artifacts where parts of the editor itself become see-through.

To solve this, the **EditorWindow** consists of **two separate windows**:
* A **host window**, which is **opaque** and filled with a black background.
* A **transparent EditorWindow**, which is rendered above the host window.

Here are the code snippets of how the windows are created from [EditorWindow.cpp](https://github.com/ArtemVetik/EduEngine/blob/main/Modules/RenderEngine/EditorWindow.cpp) and [RuntimeWindow.cpp](https://github.com/ArtemVetik/EduEngine/blob/main/Modules/RenderEngine/RuntimeWindow.cpp):

```cpp
// host window behind all windows
m_HostWindow = CreateWindowEx(
	0,
	L"HostWindow",
	L"Host Window",
	WS_OVERLAPPEDWINDOW,
	CW_USEDEFAULT,
	CW_USEDEFAULT,
	GetClientWidth(),
	GetClientHeight(),
	0,
	NULL,
	GetModuleHandle(NULL),
	NULL
);

// editor window, child of the host window
auto editorWindow = CreateWindowEx(
	WS_EX_NOREDIRECTIONBITMAP | WS_EX_TOPMOST,
	L"EditorWindow",
	L"Editor Window",
	WS_CHILD | WS_VISIBLE,
	CW_USEDEFAULT,
	CW_USEDEFAULT,
	GetClientWidth(),
	GetClientHeight(),
	m_HostWindow,
	0,
	GetModuleHandle(NULL),
	0
);

auto runtimeWindow = CreateWindowEx(
	0,
	L"RuntimeWindow",
	L"Runtime Window",
	(m_Parent ? (WS_CHILD | WS_VISIBLE) : (WS_OVERLAPPEDWINDOW)),
	CW_USEDEFAULT,
	CW_USEDEFAULT,
	GetClientWidth(),
	GetClientHeight(),
	m_Parent,
	NULL,
	GetModuleHandle(NULL),
	NULL
);
```
The **RuntimeWindow** is created as usual with the `WS_CHILD` flag.

For the **EditorWindow**, the following **WinAPI** flags are used:

* `WS_EX_NOREDIRECTIONBITMAP` — Enables [DirectComposition](https://learn.microsoft.com/en-us/windows/win32/directcomp/directcomposition-portal) support.
* `WS_EX_TOPMOST` — Ensures the window is rendered above others.

When creating a **SwapChain**, different techniques are used:

* For the **Editor** window, `CreateSwapChainForComposition` is used with [DirectComposition](https://learn.microsoft.com/en-us/windows/win32/directcomp/directcomposition-portal).
* For the **Runtime** window, the usual `CreateSwapChainForHwnd` function is used.

Below is a code snippet for creating a SwapChain for both transparent and opaque windows (class [SwapChain.cpp](https://github.com/ArtemVetik/EduEngine/blob/main/Modules/Graphics/SwapChain.cpp)).

```cpp
if (transparent)
{
	mDXGIFactory->CreateSwapChainForComposition(
		m_Device->GetCommandQueue(D3D12_COMMAND_LIST_TYPE_DIRECT).GetD3D12CommandQueue(),
		&swapChainDesc,
		nullptr,
		&swapChain1
	);

	//------------------------------------------------------------------
	// Set up DirectComposition
	//------------------------------------------------------------------

	// Create the DirectComposition device
	HRESULT hr = DCompositionCreateDevice(
		nullptr,
		IID_PPV_ARGS(m_DcompDevice.ReleaseAndGetAddressOf()));
	if (FAILED(hr)) throw;

	// Create a DirectComposition target associated with the window (pass in hWnd here)
	hr = (m_DcompDevice->CreateTargetForHwnd(
		window,
		true,
		m_DcompTarget.ReleaseAndGetAddressOf()));
	if (FAILED(hr)) throw;

	// Create a DirectComposition "visual"
	hr = (m_DcompDevice->CreateVisual(m_DcompVisual.ReleaseAndGetAddressOf()));
	if (FAILED(hr)) throw;

	// Associate the visual with the swap chain
	hr = (m_DcompVisual->SetContent(swapChain1.Get()));
	if (FAILED(hr)) throw;

	// Set the visual as the root of the DirectComposition target's composition tree
	hr = (m_DcompTarget->SetRoot(m_DcompVisual.Get()));
	if (FAILED(hr)) throw;

	hr = (m_DcompDevice->Commit());
	if (FAILED(hr)) throw;
}
else
{
	mDXGIFactory->CreateSwapChainForHwnd(
		m_Device->GetCommandQueue(D3D12_COMMAND_LIST_TYPE_DIRECT).GetD3D12CommandQueue(),
		window,
		&swapChainDesc,
		nullptr,
		nullptr,
		&swapChain1);
}
```

## DirectX 12 API Abstraction

The primary file containing most of the interfaces for the rendering engine abstraction is [IRenderEngine.h](https://github.com/ArtemVetik/EduEngine/blob/main/Modules/RenderEngine/IRenderEngine.h). The key interfaces worth noting are **IRenderEngine** and **IEditorRenderEngine**. These interfaces provide functions for adding and removing all necessary graphics resources, as well as draw functions.

Static functions are used to create rendering engines. For example, here’s the function for creating a **runtime RenderEngine**:

```cpp
std::shared_ptr<IRenderEngine> IRenderEngine::Create(const RuntimeWindow& mainWindow, const Timer& timer)
{
    auto renderEngine = std::make_shared<RenderEngine>(timer);
    renderEngine->StartUp(mainWindow);

    return renderEngine;
}
```

In **EduEngine**, only the **DirectX 12 API** is used, so the `IRenderEngine::Create` function instantiates a **RenderEngine** object that utilizes **DirectX 12**.

The `IRenderEngine` can be thought of as a **render world**, where render objects can be added or removed. All render objects are also abstract:

* The `IRenderObject` interface provides functions for setting an abstract `IMesh` or `IMaterial`.
* Inside `IMaterial`, an abstract `ITexture` can be assigned.

## Render Objects and Material System

As mentioned earlier, RenderEngine provides functions for adding and removing various render objects. It also maintains internal lists of all render objects:

```cpp
std::vector<std::shared_ptr<RenderObject>> m_RenderObjects;
std::vector<std::shared_ptr<SharedMeshD3D12Impl>> m_SharedMeshes;
std::vector<std::shared_ptr<TextureD3D12Impl>> m_Textures;
std::vector<std::shared_ptr<MaterialD3D12Impl>> m_Materials;
std::vector<std::shared_ptr<CameraInternal>> m_Cameras;
std::vector<std::shared_ptr<Light>> m_Lights;
std::vector<std::shared_ptr<ParticleSystemD3D12>> m_ParticleSystems;
```

However, when an object is added, it is **not immediately loaded into memory** but instead stores only minimal information required for later loading.

For example, the `TextureD3D12Impl` class, which implements the `ITexture` interface, stores the path to the **.dds** file upon creation. This class also includes additional `Load` and `Free` functions (see [TextureD3D12Impl.cpp](https://github.com/ArtemVetik/EduEngine/blob/main/Modules/RenderEngine/TextureD3D12Impl.cpp)):

```cpp
void TextureD3D12Impl::Load()
{
    if (m_RefCount > 0)
    {
	m_RefCount++;
	return;
    }

    m_Texture = std::make_shared<TextureD3D12>(m_Device, std::wstring(m_FilePath), QueueID::Direct);
    // setup D3D12_SHADER_RESOURCE_VIEW_DESC
    // ...
    m_Texture->CreateSRVView(&srvDesc, false);

    m_RefCount = 1;
}

void TextureD3D12Impl::Free()
{
    if (m_RefCount <= 0)
        return;

    m_RefCount--;

    if (m_RefCount == 0)
    {
	m_Texture.reset();
    }
}
```

You can see that this class has its own **RefCount**, which prevents resource duplication and allows tracking when a resource can be unloaded from memory.

The same functions are implemented in `SharedMeshD3D12Impl` and `MaterialD3D12Impl`. The `MaterialD3D12Impl` class, for instance, stores a set of numerical parameters and the main texture. This makes its Load and Free functions simpler (see [MaterialD3D12Impl.cpp](https://github.com/ArtemVetik/EduEngine/blob/main/Modules/RenderEngine/MaterialD3D12Impl.cpp)):

```cpp
void MaterialD3D12Impl::Load()
{
    if (m_RefCount > 0)
    {
        m_RefCount++;
        return;
    }

    if (m_MainTexture)
        m_MainTexture->Load();

    m_RefCount = 1;
}

void MaterialD3D12Impl::Free()
{
    if (m_RefCount <= 0)
	return;
	
    m_RefCount--;

    if (m_RefCount == 0)
    {
	if (m_MainTexture)
	    m_MainTexture->Free();
    }
}
```

The `RenderObject` class serves as the core class for objects that need to be rendered. It stores a **material** and a **mesh** while also providing functions to configure them (see [RenderObject.cpp](https://github.com/ArtemVetik/EduEngine/blob/main/Modules/RenderEngine/RenderObject.cpp)):

```cpp
void RenderObject::SetMesh(IMesh* mesh)
{
    if (m_Mesh == mesh)
	return;

    if (m_Mesh)
	m_Mesh->Free();

    m_Mesh = dynamic_cast<SharedMeshD3D12Impl*>(mesh);

    if (m_Mesh)
	m_Mesh->Load();
}

void RenderObject::SetMaterial(IMaterial* material)
{
    if (m_Material == material)
	return;

    if (m_Material)
	m_Material->Free();

    m_Material = dynamic_cast<MaterialD3D12Impl*>(material);

    if (m_Material)
	m_Material->Load();
}
```

Thus, if multiple **RenderObjects** use the same material or mesh, the engine does not duplicate resources but loads only **one copy** of the resource into memory.

Additionally, if a **RenderObject** is removed and no other objects reference its material or mesh, those resources are **automatically freed from memory**. This means that while **RenderEngine** can store a large number of **textures, meshes, and materials**, only those actually used by **render objects** are loaded into memory.

## Runtime Render Engine
In progress... _This section will describe the initialization of the render engine, the rendering cycle, and explain the Camera, Light, and ParticleSystem objects. See [RenderEngine.cpp](https://github.com/ArtemVetik/EduEngine/blob/main/Modules/RenderEngine/RenderEngine.cpp)._

## Editor Render Engine
In Progress... _This section will describe the structure of EditorRenderEngine, the creation of a custom ImGui backend, and the process of passing data from ImGui.NET in C# to C++. Also, cover the implementation of texture and mesh previews. See [EditorRenderEngine.cpp](https://github.com/ArtemVetik/EduEngine/blob/main/Modules/RenderEngine/EditorRenderEngine.cpp)._

## Debug Renderer System
In Progress... _This section will describe the debug renderer system. See [DebugRendererSystem.cpp](https://github.com/ArtemVetik/EduEngine/blob/main/Modules/RenderEngine/DebugRendererSystem.cpp)._

## Graphics Techniques
In progress... _This section will cover the implementation of lighting, cascade shadow maps, deferred rendering, GPU particle system with screen-space collision and async compute, post-processing, skybox, and in-game UI, Ray Picking._

* [CSMRendering.h](https://github.com/ArtemVetik/EduEngine/blob/main/Modules/RenderEngine/CSMRendering.h)
* [DeferredRendering.h](https://github.com/ArtemVetik/EduEngine/blob/main/Modules/RenderEngine/DeferredRendering.h)
* [RayPicking.h](https://github.com/ArtemVetik/EduEngine/blob/main/Modules/RenderEngine/RayPicking.h)
* [SkyboxRendering.h](https://github.com/ArtemVetik/EduEngine/blob/main/Modules/RenderEngine/SkyboxRendering.h)
* [ImGuiD3D12Impl.h](https://github.com/ArtemVetik/EduEngine/blob/main/Modules/RenderEngine/ImGuiD3D12Impl.h)
* [ParticleSystemD3D12.h](https://github.com/ArtemVetik/EduEngine/blob/main/Modules/RenderEngine/ParticleSystemD3D12.h)
* [RenderPasses.h](https://github.com/ArtemVetik/EduEngine/blob/main/Modules/RenderEngine/RenderPasses.h)