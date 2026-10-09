# Building on Linux

The canonical development tree is `build/`.

```bash
./configure.sh
cmake --build build -j
ctest --test-dir build --output-on-failure
./run.sh
```

`configure.sh` enables IFC and searches for IfcOpenShell in `PARAMETRIC_CAD_IFCOPENSHELL_ROOT`, `../deps/ifcopenshell-v071`, or `/tmp/ifcopenshell-v071-install`. If IFC is unavailable, configure explicitly with `-DPARAMETRIC_CAD_ENABLE_IFC=OFF`.

For a non-IFC build:

```bash
cmake -S . -B build -G Ninja -DPARAMETRIC_CAD_ENABLE_IFC=OFF
cmake --build build -j
```
