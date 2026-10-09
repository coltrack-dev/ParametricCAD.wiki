# Selection Architecture

`SelectionAdapter` and `CadViewer::SelectionState` normalize OCCT selection. Feature IDs are application identity; subshape references are typed and resolved against current geometry. `SelectionResolver` maps snapshots to controller operations; tree selections return through stable IDs.
