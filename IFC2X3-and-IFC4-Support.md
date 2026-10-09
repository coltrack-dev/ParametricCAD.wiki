# IFC2X3 and IFC4 Support

The default IFC configuration links the pinned IfcOpenShell v0.7.1 adapter and IFC2X3/IFC4 schema libraries. CMake validates headers and libraries. Builds without the dependency omit the Import IFC action rather than exposing a non-functional placeholder.
