# Revolve and Sweep

Revolve consumes a closed Sketch and a Global X/Y/Z axis, Sketch Line, or linear Model Edge. For a Sketch Line use Pick Axis and click the line; the axis type alone is not a selection. Sweep is staged: select profile, click Pick Path, choose a Model Edge or open Sketch path, then Commit. Model Edge references use owner ID plus `TopologicalReference`; Sketch paths use stable IDs and `SketchPathBuilder`.
