# CLAYER (System Variable)

Sets the current layer, the layer that new objects are placed on.

| | |
|---|---|
| **Type** | String |
| **Saved in** | Drawing |
| **Default** | 0 |
| **Since** | 0.1.3 |

## Notes
- Type `CLAYER` with a layer name to make that layer current. The layer must already exist.
- Type `CLAYER` and press Enter without a name to see the current layer.
- [`SETVAR`](SETVAR-Command) can only read this variable. The [`LAYER`](LAYER-Command) manager and the layer control on the ribbon also set it.

## Related

[`LAYER`](LAYER-Command) · [`CECOLOR`](CECOLOR-System-Variable) · [`CELTYPE`](CELTYPE-System-Variable) · [`CENTERLAYER`](CENTERLAYER-System-Variable)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
