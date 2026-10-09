# Undo and Redo

`ModelingController` owns a Qt `QUndoStack`. Feature edits, Sketch operations, placement, visibility metadata, and import commits use commands. Preview and cancel create no history entry; multi-corner edits are atomic. Undo history is not stored in `.pcad`.
