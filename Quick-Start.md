# Submodule Initialization

After cloning the repository, run the following command to initialize all submodules:

```bash
git submodule update --init --recursive
```

# Building from Source

To build the engine, simply open the `EduEngine.sln` in Visual Studio and build in Debug or Release mode.

If you encounter an error related to an incorrect MSVC version, follow these steps:

1. Inside the Visual Studio Installer, install the `MSVC v143 - VS 2022 C++ x64/x86 build tools (Latest)` component.
2. Open `EduEngine.sln`, then open the properties for the `CoreInterop` project.
3. Go to `Advanced` -> `MSVC Toolset Version` and select the latest available version.

After that, the solution should build without errors.

# Running Demo Projects

To open any of the demo projects from the `SampleProjects` folder, follow these steps:

1. Build the engine in Release mode. All demo projects use the release versions of the engine libraries.
2. Open the demo project's `.sln` file and build the project (the configuration does not matter). A `.dll` file for the demo project will be generated in the `bin` folder.
3. Launch `EduEngine`. In the first dialog, select the folder with assets, and in the second dialog, specify the path to the demo project's `.dll` file (located in the `bin` folder).
> Alternative option: use [EduEngineLauncher](https://github.com/ArtemVetik/EduEngineLauncher) to run projects.

After that, the engine editor should open and the resources from the selected project will be loaded.
