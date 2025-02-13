# Physics Module

**EduEngine** uses [PhysX SDK 5.4.2](https://github.com/NVIDIA-Omniverse/PhysX/releases/tag/106.1-physx-5.4.2) for physics simulation. This module implements:
- **Rigidbody**
- Three collider types: **box, sphere, capsule**
- **Triggers** for all colliders
- Event callbacks: **onContact** and **onTrigger**

Similar to [RenderEngine](https://github.com/ArtemVetik/EduEngine/wiki/RenderEngine-Module), the **Physics Module** abstracts PhysX SDK, exposing only interfaces to high-level modules.

## PhysX SDK Abstraction

The physics API is defined in three interfaces:
- [`IPhysicsWorld.h`](https://github.com/ArtemVetik/EduEngine/blob/main/Modules/Physics/IPhysicsWorld.h)
- [`IPhysicsObject.h`](https://github.com/ArtemVetik/EduEngine/blob/main/Modules/Physics/IPhysicsObject.h)
- [`IPhysicsShape.h`](https://github.com/ArtemVetik/EduEngine/blob/main/Modules/Physics/IPhysicsShape.h)

The **main interface** is `IPhysicsWorld`, which allows adding/removing physics objects and updating physics.

```cpp
class PHYSICS_API IPhysicsWorld
{
public:
    virtual IPhysicsObject* AddBody(DirectX::SimpleMath::Vector3 position, DirectX::SimpleMath::Quaternion rotation, bool isStatic) = 0;
    virtual void RemoveBody(IPhysicsObject* object) = 0;
    virtual IPhysicsShape* CreateShape(ColliderShape& geometry, void* userData) = 0;
    virtual void RemoveShape(IPhysicsShape* shape) = 0;
    virtual void Update() = 0;
};
```

### Physics Factory

`PhysicsFactory` creates physics world instance. Since **EduEngine** only uses PhysX SDK, it returns a PhysX-based implementation. However, this design allows replacing PhysX with another physics engine if needed.

```cpp
std::shared_ptr<IPhysicsWorld> PhysicsFactory::Create()
{
    return std::static_pointer_cast<IPhysicsWorld>(std::make_shared<PhysicsWorld>());
}
```

## PhysicsWorld Implementation

The core class implementing `IPhysicsWorld` is [PhysicsWorld.h](https://github.com/ArtemVetik/EduEngine/blob/main/Modules/Physics/PhysicsWorld.h). It stores all physics objects and shapes.

### Initialization

Physics initialization uses default settings, but custom **filter shaders** and **event callbacks** handle physics interactions.

```cpp
PxFilterFlags CollisionFilterShader(
    PxFilterObjectAttributes attributes0, PxFilterData filterData0,
    PxFilterObjectAttributes attributes1, PxFilterData filterData1,
    PxPairFlags& pairFlags, const void*, PxU32)
{
    pairFlags = PxPairFlag::eCONTACT_DEFAULT;
    pairFlags |= PxPairFlag::eNOTIFY_TOUCH_FOUND;
    pairFlags |= PxPairFlag::eNOTIFY_TOUCH_LOST;
    pairFlags |= PxPairFlag::eNOTIFY_CONTACT_POINTS;
    return PxFilterFlag::eDEFAULT;
}
```
A custom filter allows detecting events such as _"contact begin"_, _"contact end"_ and retrieving _contact point_ information. Details about callback implementation will be described later.

Setting up the PhysX scene:

```cpp
PxSceneDesc sceneDesc(m_Physics->getTolerancesScale());
sceneDesc.gravity = PxVec3(0.0f, -9.81f, 0.0f);
m_Dispatcher = PxDefaultCpuDispatcherCreate(2);
sceneDesc.cpuDispatcher = m_Dispatcher;
sceneDesc.filterShader = CollisionFilterShader; // Custom filter
sceneDesc.simulationEventCallback = &m_EventCallback; // Event callbacks

m_Scene = m_Physics->createScene(sceneDesc);
```

### Physics Update

Physics updates at **120 Hz**.

```cpp
void PhysicsWorld::Update()
{
    m_Scene->simulate(1 / 120.0f);
    m_Scene->fetchResults(true);
}
```

## PhysXObject (Rigidbody)

[`PhysXObject.h`](https://github.com/ArtemVetik/EduEngine/blob/main/Modules/Physics/PhysXObject.h) represent a **rigidbody**. The constructor sets the object's position and determines whether it's **static** or **dynamic**.

```cpp
if (isStatic)
    m_Actor = physics->createRigidStatic(pxTransform);
else
    m_Actor = physics->createRigidDynamic(pxTransform);
```

Objects can have multiple colliders attached using `AttachShape` and `DetachShape`. Here is an example of the `AttachShape` function (`DetachShape` works similarly):

```cpp
void PhysXObject::AttachShape(IPhysicsShape* shape)
{
    PhysXShape* physXShape = dynamic_cast<PhysXShape*>(shape);
    assert(physXShape != nullptr);
    
    m_Actor->attachShape(physXShape->GetPxShape());
    
    if (!m_Static)
        PxRigidBodyExt::updateMassAndInertia(*m_Actor->is<PxRigidDynamic>(), 10.0f);
}
```

The interface `IPhysicsObject.h` also defines the basic API for a physics object, such as `AddForce`, `SetLinearVelocity`, `SetAngularVelocity`, `FreezePosition`, `FreezeRotation`, `SetMass`, etc.

## PhysXShape (Collider/Trigger)

[`PhysXShape.h`](https://github.com/ArtemVetik/EduEngine/blob/main/Modules/Physics/PhysXShape.h) represent a **collider** or **trigger**. To define the collider shape, the `ColliderShape` struct is passed to the `PhysXShape` constructor:

```cpp
struct PHYSICS_API ColliderShape
{
    ColliderType type;
    union {
        struct { float width, height, depth; } box;
        struct { float radius; } sphere;
        struct { float radius, halfHeight; } capsule;
    };
    
    ColliderShape(float w, float h, float d) : type(ColliderType::Box), box{ w, h, d } {}
    ColliderShape(float r) : type(ColliderType::Sphere), sphere{ r } {}
    ColliderShape(float r, float h) : type(ColliderType::Capsule), capsule{ r, h } {}
};
```

This structure defines three shapes: **box**, **sphere**, and **capsule**. In the `PhysXShape` constructor, a `PxMaterial` is also created for each object.

> [!Note]
> The better approach would be to avoid creating a `PxMaterial` for every `PxShape`, and instead extract it into a separate class to be shared across multiple `PxShapes`.

Inside `PhysXShape`, physics callbacks are also set up, but they will be discussed later.

To convert a collider into a trigger (or vice versa), the `SetTrigger` function is implemented:

```cpp
void PhysXShape::SetTrigger(bool isTrigger)
{
    m_Shape->setFlag(PxShapeFlag::eSIMULATION_SHAPE, !isTrigger);
    m_Shape->setFlag(PxShapeFlag::eTRIGGER_SHAPE, isTrigger);
    
    PxFilterData filterData;
    filterData.word0 = 1;
    m_Shape->setSimulationFilterData(filterData);
}
```

## Physics Callbacks

In EduEngine, physical events **onContact** and **onTrigger** are implemented. The implementation is located in the class [`PhysXSimulationEventCallback.h`](https://github.com/ArtemVetik/EduEngine/blob/main/Modules/Physics/PhysXSimulationEventCallback.h), which implements the `PxSimulationEventCallback` interface. But before we dive into this class, let's return to the `PhysXShape` class.

In the constructor of `PhysXShape`, alongside the collider shape, a `void* userData` is also passed. A pointer to custom data can be stored in any `PxShape`, for example, in the following way:

```cpp
m_Shape->userData = userData;
```

However, in the current implementation, the passed `userData` is wrapped in the `PhysXShapeUserData` structure, which also stores a pointer to its own `PhysXShape`. This allows casting `userData` from `PxShape` to `PhysXShapeUserData` and retrieving a pointer to the `PhysXShape`.

```cpp
class PhysXShapeUserData
{
public:
    PhysXShape* Shape;
    void* UserData;
};

// Inside PhysXShape constructor:
m_UserData.Shape = this;
m_UserData.UserData = userData;
m_Shape->userData = &m_UserData;
```

To jump ahead, I’ll mention that the `void* userData` passed in the constructor is actually a pointer to a C# `Collider` class. It is important to store this pointer inside the `PhysXShape` and return it during physical callbacks.

`PhysXShape` stores a set of function pointers and also contains functions for setting and invoking these callbacks:

```cpp
// PhysXShape fields
std::function<void(void*)> m_TriggerEnter;
std::function<void(void*)> m_TriggerExit;
std::function<void(PhysXCollisionData)> m_CollisionEnter;
std::function<void(PhysXCollisionData)> m_CollisionExit;

// PhysXShape functions
void SetTriggerEnterCallback(std::function<void(void*)> callback) override;
void SetTriggerExitCallback(std::function<void(void*)> callback) override;
void SetCollisionEnterCallback(std::function<void(PhysXCollisionData)> callback) override;
void SetCollisionExitCallback(std::function<void(PhysXCollisionData)> callback) override;

void CallTriggerEnter(void* otherUserData);
void CallTriggerExit(void* otherUserData);
void CallCollisionEnter(PhysXCollisionData collisionData);
void CallCollisionExit(PhysXCollisionData collisionData);
```

The `PhysXCollisionData` class is used for collision callbacks, where additional information about all contact points can be retrieved:

```cpp
class PHYSICS_API PhysXCollisionContactData
{
public:
    DirectX::XMFLOAT3 Point;
    DirectX::XMFLOAT3 Normal;
    DirectX::XMFLOAT3 Impulse;
    float Separation;
};

class PHYSICS_API PhysXCollisionData
{
public:
    static constexpr int MaxContacts = 8;
    void* OtherUserData;
    int ContactCount;
    PhysXCollisionContactData Contacts[MaxContacts];
};
```

Now, let's return to `PhysXSimulationEventCallback` and examine how the handling of the `onTrigger` event is implemented:

```cpp
void PhysXSimulationEventCallback::onTrigger(PxTriggerPair* pairs, PxU32 count)
{
    for (PxU32 i = 0; i < count; i++)
    {
	PhysXShapeUserData* userData = (PhysXShapeUserData*)pairs[i].triggerShape->userData;
	PhysXShapeUserData* otherUserData = (PhysXShapeUserData*)pairs[i].otherShape->userData;
		
	if (pairs[i].status == PxPairFlag::eNOTIFY_TOUCH_FOUND)
	    userData->Shape->CallTriggerEnter(otherUserData->UserData);
	else if (pairs[i].status == PxPairFlag::eNOTIFY_TOUCH_LOST)
	    userData->Shape->CallTriggerExit(otherUserData->UserData);
    }
}
```

Using `PxTriggerPair*` pairs, you can obtain the `triggerShape` and `otherShape`, which are both `PxShape`. Since each `PxShape` has a `userData` and we know in advance the format of this `userData`, we cast the `void*` to `PhysXShapeUserData*`. This allows us to retrieve information about the two `PhysXShape` objects and their `userData` (from `PhysXShapeUserData`). By using a pointer to `PhysXShape`, we can call the `CallTriggerEnter` or `CallTriggerExit` functions.

The same approach is used for the `onContact` function, except that it additionally fills the `PhysXCollisionData` class with contact information.

Thus, any object using `PhysXShape` can pass a callback function to it by calling the corresponding function (e.g., `SetTriggerEnterCallback`). When a physical event occurs, this callback will be triggered and will return some custom data. The trigger callback immediately returns `void* userData`, while the collision callback returns a class with data that also contains `void* userData`. This `userData` will be crucial for implementing physical callbacks in the C# scripting system. For more details on what is passed in `userData` and how it is used in C#, refer to the [CoreInterop](https://github.com/ArtemVetik/EduEngine/wiki/CoreInterop-Module) module page.