# IFC Import Overview

IFC is optional and is enabled by `PARAMETRIC_CAD_ENABLE_IFC`. `File -> Import IFC...` parses the source in a worker phase, reports progress, supports cooperative cancellation, and commits the prepared products to the current `Body` in one undoable import command.

Imported products are read-only `ImportedFeature` instances. Their normalized B-Rep and IFC provenance are stored in `.pcad`, so reopening does not require the original IFC.
