# IFC Import Architecture

`IfcOpenShellAdapter` is isolated in `src/import`. `IfcImporter` prepares products/metadata and the GUI commits them through the generic Body append/import command path. IFC dependencies do not reach core viewer or visibility classes.
