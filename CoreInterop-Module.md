# CoreInterop Module

The **CoreInterop** module serves as a crucial bridge between the C# framework and low-level C++ systems. This module utilizes the specialized language [C++/CLI](https://learn.microsoft.com/en-us/cpp/dotnet/dotnet-programming-with-cpp-cli-visual-cpp?view=msvc-170).

CoreInterop is designed to be a thin interop layer without any additional business logic of the engine. Its primary purpose is to provide an API accessible from .NET modules, allowing interaction with low-level components. Consequently, most classes in this module are simple wrappers around C++ functions. However, some special considerations exist, particularly regarding string conversion, delegates, and additional structure declarations.

## CoreSystems
To facilitate convenient access to low-level system pointers within **CoreInterop**, the [`CoreSystems.h`](https://github.com/ArtemVetik/EduEngine/blob/main/Modules/CoreInterop/CoreSystems.h) class is implemented. This class is a singleton that receives pointers to all core systems in its constructor. `CoreSystems` is initialized at the engine startup.

```cpp
class COREINTERLOP_API CoreSystems
{
public:
    CoreSystems(IRenderEngine*	     renderEngine,
		IEditorRenderEngine* editorRenderEngine,
		IPhysicsWorld*	     physicsWorld,
		Timer*		     runtimeTimer,
		Timer*		     editorTimer);

    static CoreSystems* GetInstance();

    IRenderEngine* GetRenderEngine() const { return m_RenderEngine; }
    IEditorRenderEngine* GetEditorRenderEngine() const { return m_EditorRenderEngine; }
    IPhysicsWorld* GetPhysicsWorld() const { return m_PhysicsWorld; }
    Timer* GetRuntimeTimer() const { return m_RuntimeTimer; }
    Timer* GetEditorTimer() const { return m_EditorTimer; }

private:
    static CoreSystems* m_Instance;

    IRenderEngine* m_RenderEngine;
    IEditorRenderEngine* m_EditorRenderEngine;
    IPhysicsWorld* m_PhysicsWorld;
    Timer* m_RuntimeTimer;
    Timer* m_EditorTimer;
};
```

## String Conversion
The [`Utils.h`](https://github.com/ArtemVetik/EduEngine/blob/main/Modules/CoreInterop/Utils.h) class in CoreInterop provides utility methods for converting `System::String^` (managed .NET string) into `const char*` and `const wchar_t*` (unmanaged C-style strings).

```cpp
private class Utils
{
public:
    static const char* ToCharPointer(System::String^ str)
    {
	return (char*)(void*)System::Runtime::InteropServices::Marshal::StringToHGlobalAnsi(str);
    }

    static const wchar_t* ToWCharPointer(System::String^ str)
    {
    	return (wchar_t*)(void*)System::Runtime::InteropServices::Marshal::StringToHGlobalUni(str);
    }
};
```

## Interaction with RenderEngine
For communication with the native **RenderEngine**, multiple C++/CLI classes are implemented. All classes associated with render engine objects follow a specific lifecycle pattern:

- The **constructor** registers the object in the render engine.
- The **finalizer** removes the object from the render engine.
- The **destructor** explicitly calls the finalizer.

This ensures proper lifecycle management of render objects.

```cpp

private ref class LightWrapper
{
public:
    LightWrapper() {
	m_NativeLight = CoreSystems::GetInstance()->GetRenderEngine()->CreateLight();
    }
    ~LightWrapper() {
        this->!LightWrapper();
    }
    !LightWrapper() {
	if (!m_NativeLight)
		return;

	CoreSystems::GetInstance()->GetRenderEngine()->RemoveLight(m_NativeLight);
	m_NativeLight = nullptr;
    }

    // ...
}

```

[RenderEngine Interops](https://github.com/ArtemVetik/EduEngine/tree/main/Modules/CoreInterop/RenderEngine)

## Interaction with the Physics System
For communication with the physics system, [`NativePhysicsObjectWrapper.h`](https://github.com/ArtemVetik/EduEngine/blob/main/Modules/CoreInterop/Physics/NativePhysicsObjectWrapper.h) and [`NativePhysicsShapeWrapper.h`](https://github.com/ArtemVetik/EduEngine/blob/main/Modules/CoreInterop/Physics/NativePhysicsShapeWrapper.h) classes are implemented. Similar to **RenderEngine**, these classes define a constructor, destructor, and finalizer, managing the creation and deletion of physics objects in the simulation.

Additionally, structures such as `ColliderData`, `CollisionData`, and the `enum ForceMode` are declared to facilitate usage from C# code.

## Implementing Physics Callbacks
In `*NativePhysicsShapeWrapper`, a reference to a C# object (`Object^ managedObj`) is passed into the constructor. A **GCHandle** descriptor is then created for the managed object, preventing the garbage collector from deallocating it while it is being used in native code. This handle persists throughout the object's lifetime and is released only in the finalizer.

```cpp
NativePhysicsShapeWrapper::NativePhysicsShapeWrapper(ColliderData^ shape, Object^ managedObj)
{
    m_ManagedHandle = GCHandle::Alloc(managedObj);
    m_NativeShape = CoreSystems::GetInstance()->GetPhysicsWorld()->CreateShape(shape->ToNative(), GCHandle::ToIntPtr(m_ManagedHandle).ToPointer());
}

NativePhysicsShapeWrapper::!NativePhysicsShapeWrapper()
{
    if (!m_NativeShape)
	return;

    CoreSystems::GetInstance()->GetPhysicsWorld()->RemoveShape(m_NativeShape);
    m_ManagedHandle.Free();
    m_NativeShape = nullptr;
}
```

The native physics module utilizes this C# object as **userData**, allowing it to be retrieved during physics callbacks. This enables conversion of the returned `void*` pointer back into a C# object.

```cpp
void NativePhysicsShapeWrapper::OnTriggerEnter(void* otherObject)
{
    GCHandle objectGCHandle = GCHandle::FromIntPtr(IntPtr(otherObject));
    m_TriggerEnterCallback->Invoke(objectGCHandle.Target);
}
```

Additionally, **NativePhysicsShapeWrapper** is responsible for converting managed delegates into unmanaged function pointers, enabling their use in the native physics system.

```cpp
void NativePhysicsShapeWrapper::SetTriggerEnterCallback(Action<Object^>^ callback)
{
    m_TriggerEnterCallback = callback;

    m_TriggerEnterInternal = gcnew ShapeTriggerCallbackDelegate(this, &NativePhysicsShapeWrapper::OnTriggerEnter);
    IntPtr rahPtr = Marshal::GetFunctionPointerForDelegate(m_TriggerEnterInternal);
    auto callbackFunctionCpp = static_cast<void(__stdcall*)(void*)>(rahPtr.ToPointer());

    m_NativeShape->SetTriggerEnterCallback(callbackFunctionCpp);
}
```