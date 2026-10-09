# Sketch Geometry

Line uses two clicks. Rectangle creates four `SketchLine` entities from opposite corners. Circle uses center and radius. `Arc` is start, end, point-on-arc; `Center Arc` is center, start, end. Both Arc tools create the same persistent `SketchArc` representation. Trim and Extend operate on existing entities. Preview AIS objects are temporary and do not become model history until commit.
