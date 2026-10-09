# CNC-Milled Electronics Enclosure

This is a workflow template rather than a bundled finished design:

1. Create a base Rectangle Sketch and Extrude the outer body.
2. Create a face-attached Sketch on the top face and Pocket an inner rectangle, leaving a 2 mm wall target.
3. Add internal mounting bosses with Circle Sketches and Extrude.
4. Add connector cutouts with face-attached Rectangle/Line profiles and Pocket.
5. Apply internal 3D Fillets only where the current OCCT operation accepts the selected edges.
6. Create a separate lid feature from a Sketch/profile and keep it as a separate body branch if required by the design.
7. Save the body and lid in one `.pcad` project and verify recompute after changing the wall-driving dimensions.

The application does not provide a dedicated enclosure wizard or manufacturing/CAM operation; dimensions and feature topology must be modeled explicitly.
