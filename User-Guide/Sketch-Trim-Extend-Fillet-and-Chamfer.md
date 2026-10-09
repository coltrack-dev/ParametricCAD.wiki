# Sketch Trim, Extend, Fillet and Chamfer

Trim and Extend use `SketchTrimService` and `SketchExtendService`. Sketch Fillet and Chamfer are Line–Line corner operations. Select connected corners, change values in the persistent tool panel, preview, and press Apply/Enter. Fillet preserves Line IDs and adds an Arc plus Coincident/Tangent/Radius constraints. Chamfer shortens Lines and adds a Line. Invalid geometry must not create a history command.
