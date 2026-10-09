# Building on macOS

`run.sh` uses `build-macos/` and launches `ParametricCAD.app`.

```bash
export CMAKE_PREFIX_PATH="/path/to/qt:/path/to/occt"
./run.sh
ctest --test-dir build-macos --output-on-failure
```

Equivalent configuration:

```bash
cmake -S . -B build-macos -G Ninja \
  -DCMAKE_BUILD_TYPE=Release \
  -DPARAMETRIC_CAD_BUILD_TESTS=ON \
  -DPARAMETRIC_CAD_ENABLE_IFC=OFF
cmake --build build-macos --parallel
```

Set `Qt6_ROOT` and `OpenCASCADE_DIR` when CMake cannot find the installations. IFC is disabled by default on macOS; set `PARAMETRIC_CAD_IFCOPENSHELL_ROOT` to enable it.
