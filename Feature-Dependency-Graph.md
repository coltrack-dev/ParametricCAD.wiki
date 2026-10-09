# Feature Dependency Graph

Dependencies are stored by stable feature ID and validated by Body. Recompute follows ordered history and propagates dirty state. Typical paths are Sketch -> Extrude -> Fillet, Sketch -> Revolve, and Profile Sketch + Path Sketch -> Sweep. Hidden dependencies remain dependencies.
