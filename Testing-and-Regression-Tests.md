# Testing and Regression Tests

Run `cmake --build build -j`, `ctest --test-dir build --output-on-failure`, and `git diff --check`. Tests cover geometry, model/controller, persistence, IFC, selection, visibility, undo, Sketch, and MainWindow. GUI tests requiring OCCT display need a desktop session.
