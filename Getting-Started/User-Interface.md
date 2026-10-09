# User Interface

`MainWindow` owns menus, dock panels, toolbars, action state, and workflow coordination. `CadViewer` provides the OCCT viewport. `FeatureEditorPanel` displays the model tree, properties, groups, filters, and visibility controls.

Toolbars are grouped as File & History, Sketch, Constraints, Solid Modeling, Modify, Transform, Selection, View, Visibility, and BIM. They reuse the same `QAction` instances as menus. Toolbar position and visibility are saved by `QSettings` through `saveState()`/`restoreState()`.

The model tree is the primary place to select features. The viewport is used for face/edge/vertex picking, Sketch entity picking, snapping, transform interaction, section controls, and camera navigation.
