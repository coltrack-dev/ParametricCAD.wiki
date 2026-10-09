# Undo-Redo Architecture

`ModelingController` owns `QUndoStack`. Commands capture model-level before/after state, apply atomically, and trigger recompute/presentation refresh. Preview, camera, section, and temporary isolation are not model history.
