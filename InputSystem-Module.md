# InputSystem Module

## Description

**InputSystem** is the smallest module, consisting of only one class: `InputManager`. It is implemented using the [DirectInput](https://learn.microsoft.com/en-us/previous-versions/windows/desktop/ee418273(v=vs.85)) library, which is included in `InputManager.h`:

```cpp
#include <dinput.h>

#pragma comment(lib, "dinput8.lib")
#pragma comment(lib, "dxguid.lib")
```

The main motivation for using this library is to isolate the input system from other systems.

## Initialization

To initialize the system, you need to pass the `HINSTANCE` and `HWND` values:

```cpp
InputManager::GetInstance().Initialize(hInstance, hwnd);
```

## Compatibility

The [DirectInput](https://learn.microsoft.com/en-us/previous-versions/windows/desktop/ee418273(v=vs.85)) library can be easily used together with [XInput](https://learn.microsoft.com/en-us/windows/win32/xinput/getting-started-with-xinput) to process Xbox controller interactions.

## Functions

The `InputManager` class processes keyboard and mouse input and includes additional functions for cursor management:

- `SetCursorVisibility(bool visible)` — enables or disables the cursor.
- `ClipCursorToWindow(bool clip)` — restricts the cursor position within the window.

### References
* [InputManager.h](https://github.com/ArtemVetik/EduEngine/blob/main/Modules/InputSystem/InputManager.h)
* [InputManager.cpp](https://github.com/ArtemVetik/EduEngine/blob/main/Modules/InputSystem/InputManager.cpp)
