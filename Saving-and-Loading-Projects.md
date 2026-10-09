# Saving and Loading Projects

New `.pcad` files are ZIP-compatible containers. `manifest.json` stores feature parameters, stable IDs, dependencies, placement, visibility metadata, groups, filters, presets, and saved views. Imported B-Rep payloads are under `geometry/`. Legacy JSON remains readable. Loading validates a temporary model before replacing the active project.
