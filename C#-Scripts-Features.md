# User Scripts in the EduEngine

All user scripts should reside in a separate **C# Class Library project**. Below, the main scripting features are discussed.

## Table of Contents

1. [GameObject and Component System](#gameobject-and-component-system)
2. [Editing Fields from the Editor](#editing-fields-from-the-editor)
3. [Asset and GameObject References](#asset-and-gameobject-references)
4. [Input API](#input-api)
5. [Creating UI](#creating-ui)
6. [Physics Callbacks](#physics-callbacks)
7. [Built-in Components](#built-in-components)
8. [Script Examples](#script-examples)

---

## GameObject and Component System

The engine implements a GameObject and Component architecture. All scripts are components and can be attached to GameObjects. GameObjects can contain an arbitrary number of components and can form hierarchical structures (parent-child relationships).

To create a script, you need to create a class that inherits from `Component`. You can override necessary methods to implement game logic. Below is an example of an empty script with overridden methods: `OnGameStart`, `Update`, and `OnDestroy`.

```csharp
using EduEngine; // Import the engine module

namespace MyProject
{
    public class SampleScript : Component
    {
        public SampleScript(GameObject parent) : base(parent)
        { }

        public override void OnGameStart() 
        { 
            // ...
        }
        public override void Update()
        {
            // ...
        }
        public override void OnDestroy()
        {
            // ...
        }
    }
}
```

Inside components, you can access the parent `GameObject`, dynamically add or get components, and manipulate transformations. Below is an example of using basic `GameObject` and `Transform` APIs:

```csharp
public override void SomeMethod() 
{
    GameObject parent = GameObject.Parent;

    GameObject.AddComponent<Light>();
    parent.AddComponent<ParticleSystem>();

    Renderer renderer = GameObject.GetComponent<Renderer>();
    Collider[] colliders = parent.GetComponentsInChildren<Collider>();
    RigidBody[] bodies = parent.GetComponentsInParent<RigidBody>();

    // ...

    parent.Transform.Position += Vector3.UnitZ;
    GameObject.Transform.LocalScale += new Vector3(10, 0, 10);
}
```

You can also create new GameObjects at runtime:

```csharp
// Create a new GameObject
var newGameObject = new GameObject();

// Destroy the GameObject
newGameObject.Destroy();
```

---

## Editing Fields from the Editor

In scripts, you can declare fields that are configurable from the editor's `PropertyWindow`. To make a field editable, mark it with the `SerializeField` attribute. Below is an example of a script with `SerializeField` fields:

```csharp
using EduEngine;
using System.Numerics;

namespace MyProject
{
    internal enum TestEnum
    {
        Value1, Value2, Value3, Value4,
    }

    public class SampleScript : Component
    {
        [SerializeField] private int _testInt;
        [SerializeField] private float _testFloat;
        [SerializeField] private Vector2 _testVector2;
        [SerializeField] private Vector3 _testVector3;
        [SerializeField] private Vector4 _testVector4;
        [SerializeField] private TestEnum _testEnum;
        [SerializeField, Color] private Vector4 _testColor;
        [SerializeField, Range(-1.2f, 5.8f)] private Vector2 _testRange;
        [SerializeField, Min(0.25f)] private float _testMin;
        [SerializeField] private Dictionary<int, int> _testDictionary; // Not Supported

        private int _testInt2;
        private float _testFloat2;

        public SampleScript(GameObject parent) : base(parent)
        { }

        public override void Update() { /* ... */ }
    }
}
```

When this script is attached to a GameObject, only fields marked as `SerializeField` will be displayed in the `PropertyWindow`. Unsupported types will display a notification in the editor.

![Imgur](https://i.imgur.com/aSItTiP.png)

---

## Asset and GameObject References

In the editor, you can also assign references to certain assets and GameObjects. This is done using the `SerializeField` attribute. Below is an example of a script that accepts references to a mesh, material, texture, and game object. For demonstration purposes, some operations with these assets are performed in the `OnGameStart` method.

```csharp
public class SampleScript : Component
{
    [SerializeField] private SharedMesh _mesh;
    [SerializeField] private Material _material;
    [SerializeField] private Texture _texture;
    [SerializeField] private GameObject _someObject;

    public SampleScript(GameObject parent) : base(parent)
    { }

    public override void OnGameStart()
    {
        _material.SetMainTexture(_texture);

        var renderer = _someObject.GetComponent<Renderer>();
        renderer.SetMesh(_mesh);
        renderer.SetMaterial(_material);
    }
}
```

In the editor, assets and game objects can be selected from a dropdown menu (with a search feature). It is also possible to leave the reference as `null`.

![Imgur](https://i.imgur.com/PqtvS8O.png)

---

## Input API

Scripts can use the `Input.Runtime` API to handle keyboard and mouse input. Below is an example:

```csharp
public override void Update()
{
    if (Input.Runtime.KeyDown(KeyCode.W)) { /*...*/ }
    if (Input.Runtime.KeyPressed(KeyCode.LSHIFT)) { /*...*/ }
    if (Input.Runtime.KeyUp(KeyCode.NUMPAD1)) { /*...*/ }
    if (Input.Runtime.MouseButtonDown(MouseCode.Mouse0)) { /*...*/ }
    if (Input.Runtime.MouseButtonPressed(MouseCode.Mouse4)) { /*...*/ }
    if (Input.Runtime.MouseButtonUp(MouseCode.Mouse8)) { /*...*/ }

    Vector2 mousePos = Input.Runtime.MousePosition;
    Vector2 mouseDelta = Input.Runtime.MouseDelta;
    Vector2 scrollDelta = Input.Runtime.ScrollDelta;
}
```

---

## Creating UI

Scripts can create custom UI using [ImGui.NET](https://github.com/ImGuiNET/ImGui.NET). To do so, call `OverlayUI.Initialize()` in `OnCreate` and `OverlayUI.Destroy()` in `OnDestroy`. Custom logic can be written in the `Update` method. You can also use `Update` in any other class to implement UI logic.

```csharp
using EduEngine;
using ImGuiNET;

namespace MyProject
{
    public class UIRoot : Component
    {
        public UIRoot(GameObject parent) : base(parent)
        { }

        public override void OnAddComponent()
        {
            OverlayUI.Initialize();
        }

        public override void Update()
        {
            ImGui.ShowDemoWindow();
            // Custom UI logic...
        }

        public override void OnDestroy()
        {
            OverlayUI.Destroy();
        }
    }
}
```

---

## Physics Callbacks

Scripts can respond to physical events like `OnTriggerEnter`, `OnTriggerExit`, `OnCollisionEnter`, and `OnCollisionExit` by implementing the `IColliderCallbacks` interface. To receive collision events, the component or one of its children must have a `Collider`:

```csharp
public class TestComponent : Component, IColliderCallbacks
{
    public TestComponent(GameObject parent) : base(parent)
    { }

    public void OnCollisionEnter(CollisionData collisionData)
    {
        Collider otherCollider = (Collider)collisionData.Other;

        foreach (var contact in collisionData.Contacts)
        {
            Vector3 point = contact.Point;
            Vector3 normal = contact.Normal;
            Vector3 impulse = contact.Impulse;
            float separation = contact.Separation;
        }
    }

    public void OnCollisionExit(CollisionData collisionData)
    {
        // ...
    }

    public void OnTriggerEnter(Collider other)
    {
        // ...
    }

    public void OnTriggerExit(Collider other)
    {
        // ...
    }
}
```

---

## Built-in Components

The engine includes several built-in components that can be attached to GameObjects. All components have an API to retrieve or modify their parameters. Here is the list of built-in components:

- GameCamera
- Light
- Renderer
- Rigidbody
- BoxCollider
- SphereCollider
- CapsuleCollider
- ParticleSystem

You can also retrieve useful information using static classes:

```csharp
Vector2 screenSize = Screen.Size;
float deltaTime = EduTime.DeltaTime;
float totalTime = EduTime.TotalTime;
```

## Script Examples

The repository contains [Demo Projects](https://github.com/ArtemVetik/EduEngine/tree/main/SampleProjects) where you can find examples of ready-made scripts.