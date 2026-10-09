# Creating a Parametric Feature History

Create a base primitive or Sketch, add dependent operations, then edit an upstream parameter. `Body` marks affected features dirty, recomputes ordered dependencies, and `ModelPresenter` refreshes the result. Use Undo/Redo to verify each completed edit is one command and save/reload to verify persistent parameters.
