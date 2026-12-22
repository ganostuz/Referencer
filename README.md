# Referencer

Reference desktop app for artists with 2D and 3D viewports. It uses C++20,
OpenGL, GLFW, GLAD, Dear ImGui, Assimp, GLM, libcurl, stb_image, and toml11.

![Referencer workspace with 2D and 3D references, light settings, and the shader editor](docs/workspace.png)

## Features

- **2D reference boards:** drag images onto the window, zoom them with the
  mouse wheel, flip them, change the backdrop color, and hold Ctrl over an
  image to inspect pixels (zoomed texels, RGB and HSV values).
- **3D viewports:** import models through Assimp (OBJ, FBX, glTF, STL and
  more), orbit with the middle mouse button, zoom with the wheel, and adjust
  light color, light position, object color and scale.
- **Live shader editor:** edit a model's GLSL fragment shader and press F5 to
  recompile it.
- **Layer list:** rename layers with a double-click, toggle visibility, and
  duplicate (Shift + D), hide (H) or delete (Del) the hovered viewport.
- **Import from the internet:** download images or models by URL with libcurl.
- **Boards on disk:** save 2D boards to a custom binary `.ref2d` file and open
  them again by dropping the file onto the window.

| 2D board | Import from the internet |
| --- | --- |
| ![Eight paintings arranged on a 2D board with the image context menu open](docs/board.jpg) | ![Paintings downloaded by URL with the internet importer](docs/internet-import.jpg) |
| **Material and light settings** | **Shader editor** |
| ![Nefertiti bust lit with custom light and object colors](docs/lighting.jpg) | ![A cel-shading fragment shader edited live on a statue](docs/shader-editor.jpg) |

A sample model is included in `Referencer/resources/objects/backpack`.

## Linux

Install a C++ compiler, GNU Make, pkg-config, GLFW, Assimp, libcurl, OpenGL
development files, and either Zenity or KDialog for native file dialogs.

Arch Linux:

```sh
sudo pacman -S --needed base-devel pkgconf glfw assimp curl mesa zenity
```

Ubuntu/Debian:

```sh
sudo apt install build-essential pkg-config libglfw3-dev libassimp-dev \
  libcurl4-openssl-dev libgl1-mesa-dev zenity
```

Build and run from the repository root:

```sh
make
make run
```

Use `make debug` for an unoptimized build with debug symbols. The executable
is written to `bin/Referencer`, and runtime resources are copied to
`bin/resources`.

Referencer prefers X11 (or XWayland in a Wayland session) when `DISPLAY` is
available because Dear ImGui native multi-viewports require global window
positioning. On pure Wayland, the app falls back to a single native window and
keeps all ImGui viewports inside it.

## Windows

The Windows build uses GNU Make and the UCRT64 toolchain from
[MSYS2](https://www.msys2.org/). In an MSYS2 UCRT64 shell, install:

```sh
pacman -S --needed mingw-w64-ucrt-x86_64-gcc mingw-w64-ucrt-x86_64-make \
  mingw-w64-ucrt-x86_64-pkgconf mingw-w64-ucrt-x86_64-glfw \
  mingw-w64-ucrt-x86_64-assimp mingw-w64-ucrt-x86_64-curl
```

Build and run:

```sh
mingw32-make
mingw32-make run
```

Create a relocatable artifact directory:

```sh
mingw32-make package
```

This writes `dist/Referencer-windows-x64` with `Referencer.exe`, resources, and
all required MinGW runtime DLLs. The executable keeps the Win32 entry point,
native dialogs, and embedded icon.

