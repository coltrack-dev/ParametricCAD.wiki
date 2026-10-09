# Architecture Overview

```mermaid
flowchart TB
    UI[Qt MainWindow\nFeatureEditorPanel / CadViewer]
    APP[Application services\nModelingController / ProjectController / VisibilityManager]
    CMD[Commands and services\nQUndoStack / FeatureCommands / Sketch builders]
    MODEL[Body -> ParametricFeature]
    OCCT[OCCT TopoDS_Shape]
    PRES[ModelPresenter -> AIS]
    FILE[ProjectFile / ProjectArchive]
    UI --> APP --> CMD --> MODEL --> OCCT
    MODEL --> PRES --> UI
    FILE <--> APP
```

Model geometry belongs to features and builders. UI coordinates actions; `CadViewer` visualizes and interacts but does not construct parametric geometry.
