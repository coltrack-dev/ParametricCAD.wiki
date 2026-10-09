# Installation

Required components:

- CMake 3.24+ and Ninja (recommended);
- a C++20 compiler;
- Qt 6 Core, Gui, Widgets, OpenGL, OpenGLWidgets, Concurrent, and Test for tests;
- Open CASCADE Technology modeling and visualization libraries;
- minizip for portable `.pcad` containers;
- IfcOpenShell v0.7.1 only for IFC-enabled builds.

The repository does not vendor these dependencies. Install them with the native package manager or a controlled CMake toolchain, then provide `CMAKE_PREFIX_PATH`, `Qt6_ROOT`, or `OpenCASCADE_DIR` as appropriate.

See [Building on Linux](Building-on-Linux), [Windows](Building-on-Windows), and [macOS](Building-on-macOS).
