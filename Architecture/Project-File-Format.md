# Project File Format

New `.pcad` files are ZIP-compatible. `manifest.json` stores schema, features, IDs, dependencies, placement, visibility metadata, groups, filters, presets, and saved views. Imported geometry is stored in compressed geometry entries. Legacy JSON remains readable; undo history is not serialized. See the repository [PCAD format reference](https://github.com/coltrack-dev/ParametricCAD/blob/main/docs/PCAD_FORMAT.md).
