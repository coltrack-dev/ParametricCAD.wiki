# Selection and Snapping

Selection modes are Object, Face, Edge, and Vertex. OCCT selection is normalized to stable feature IDs and typed subshape references; tree and viewport share an application selection snapshot. `SnapManager` caches endpoints, midpoints, and bounded intersections. Ghosted features are visible but excluded from selection, snap, and transform.
