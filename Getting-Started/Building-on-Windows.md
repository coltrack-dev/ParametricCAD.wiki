# Building on Windows

Use Visual Studio 2022, Qt 6, OpenCASCADE, Ninja, vcpkg minizip, and the repository preset. Set `Qt6_ROOT`, `OpenCASCADE_DIR`, and `VCPKG_ROOT`, then run `cmake --preset windows-msvc-release`, `cmake --build --preset windows-msvc-release`, and `ctest --test-dir build-win --output-on-failure`. The preset disables IFC; enable it only after providing a compatible IfcOpenShell installation.
