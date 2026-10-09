# Features

Implemented areas include:

| Area | Implemented functionality |
|---|---|
| Primitives | Box, Cylinder, Cone, Sphere, Torus, Hexagon |
| Sketch | XY/XZ/YZ and planar-face Sketches; Line, Rectangle, Circle, Arc, Center Arc, Trim, Extend, constraints |
| Operations | Extrude, Pocket, Push/Pull, Revolve, Sweep, Shell, Offset, Loft |
| Modify | 3D Fillet/Chamfer, Boolean Fuse/Cut/Common, Linear Pattern, Path Pattern |
| Interaction | Object/Face/Edge selection, snapping, transform gizmo, viewport navigation |
| Visibility | Hide/Show, Isolate, Ghost Others, groups, filters, presets, spatial visibility |
| View | Fit All, orthographic controls, section clipping, saved views, display modes |
| BIM | Optional IfcOpenShell import, BIM Navigator, read-only BIM Inspector |
| Persistence | Native ZIP-compatible `.pcad`, legacy JSON loading, feature visibility and saved views |

Feature availability in the menus and persistence registry is not identical for every advanced class. Check [Parametric Model](../Architecture/Parametric-Model) before using a class in an automated workflow.
