# Creating Sketches

Choose **Create Sketch**. With no face selected, choose **XY Plane**, **XZ Plane**, or **YZ Plane**. With exactly one planar face selected, **Selected Planar Face** is also available. Every choice creates a `SketchFeature` and enters the same edit mode.

Finish with **Finish Sketch**. The placement is stored as `SketchSupportType` plus the support reference for a face. Geometry is transformed through `SketchFeature::currentFrame()`.

Constraints and geometry retain stable `SketchEntityId` values. See [Sketch Geometry](Sketch-Geometry) and [Sketch Constraints](Sketch-Constraints).
