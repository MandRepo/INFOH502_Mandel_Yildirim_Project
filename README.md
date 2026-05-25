# INFO-H502 – 3D Graphics Project

Project created by **Yildirim Emirhan** and **Mandel Eliot**, inspired by the exercises from the INFOH-502 course.

OpenGL scene featuring a car, dynamic lighting, shadows, cubemap reflections, and particle effects.

---

## Dependencies

All libraries are bundled in the `libraries/` folder — no manual installation needed:

| Library | Purpose |
|---|---|
| [GLFW](https://www.glfw.org/) | Window & input management |
| [GLAD](https://glad.dav1d.de/) | OpenGL function loader |
| [GLM](https://github.com/g-truc/glm) | Math (vectors, matrices) |
| [STB](https://github.com/nothings/stb) | Image loading (`stb_image`) |

---

## Build & Run

### Recommended — Visual Studio (integrated CMake)

This project was developed and tested using **Visual Studio**, which includes a built-in CMake launcher. Simply open the project folder (`File > Open > Folder`), select the `x64-debug` preset, and hit the build/run button.

### Windows — command line (MSVC)

>  Make sure to open the **x64 Native Tools Command Prompt for VS 2022**, not the regular Developer PowerShell.

```bash
# 1. Configure (debug build)
cmake --preset x64-debug

# 2. Build
cmake --build out/build/x64-debug

# 3. Run
.\out\build\x64-debug\project\main.exe
```

For a **release** build, replace `x64-debug` with `x64-release`.

### Linux / macOS

```bash
mkdir build && cd build
cmake ..
make
./project/main
```