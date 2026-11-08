# CELTYPE (System Variable)

Shows the linetype that new objects get.

| | |
|---|---|
| **Type** | String |
| **Saved in** | Drawing |
| **Default** | ByLayer |
| **Since** | 0.6.9 |

## Notes
- [`SETVAR`](SETVAR-Command) can only read this variable. Use [`LINETYPE`](LINETYPE-Command) (Set current) to change it.
- ByLayer means new objects use the linetype of their layer.

## Related

[`LINETYPE`](LINETYPE-Command) · [`CELTSCALE`](CELTSCALE-System-Variable) · [`CECOLOR`](CECOLOR-System-Variable) · [`CLAYER`](CLAYER-System-Variable)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
