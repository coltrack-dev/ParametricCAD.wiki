# ParametricCAD

ParametricCAD is a C++20 desktop parametric CAD application built with Qt 6 and Open CASCADE Technology (OCCT). It stores an editable feature history in `.pcad` projects and presents the resulting B-Rep through an OCCT viewer.

## Start here

- [Features](Features)
- [Quick Start](Quick-Start)
- [Installation](Installation)
- [Building on Linux](Building-on-Linux)
- [User Interface](User-Interface)
- [Creating Sketches](Creating-Sketches)
- [Saving and Loading Projects](Saving-and-Loading-Projects)

## Architecture

The canonical runtime model is `Body`, which owns ordered `ParametricFeature` objects. `ModelingController` applies operations and pushes undoable commands. `ModelPresenter` synchronizes the model with `CadViewer`; `ProjectController` coordinates validated project I/O.

```mermaid
flowchart LR
    UI[MainWindow / FeatureEditorPanel / CadViewer]
    C[ModelingController]
    B[Body]
    F[ParametricFeature history]
    P[ModelPresenter]
    V[OCCT AIS viewer]
    PF[ProjectFile .pcad]
    UI --> C --> B --> F
    B --> P --> V
    PF <--> C
```

## Status boundary

Primitive modeling, Sketch, profile operations, visibility management, undo/redo, project persistence, and optional IFC import are implemented. Exact UI and persistence coverage varies by feature; consult [Features](Features) and the individual guide pages before relying on an advanced feature in production.

The repository documentation is authoritative for current behavior. Planned items in the repository [Roadmap](https://github.com/coltrack-dev/ParametricCAD/blob/main/docs/ROADMAP.md) are not presented here as completed functionality.
