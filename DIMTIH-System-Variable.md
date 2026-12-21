# DIMTIH (System Variable)

Keeps text between the extension lines horizontal.

| | |
|---|---|
| **Type** | Integer |
| **Saved in** | Drawing (in the dimension style) |
| **Default** | The current dimension style's value |
| **Since** | 2026.48.0 |

## Values
| Value | Meaning |
|---|---|
| 0 | Off. |
| 1 | On. |

## Notes
- Type `DIMTIH` with a value, or set it through [`SETVAR`](SETVAR-Command), to override the current dimension style for the dimensions drawn next. The override is dropped when another dimension style becomes current.
- Type `DIMTIH` with no value to see the value in effect and enter a new one.
- [`DIMSTYLE`](DIMSTYLE-Command) changes the style itself; [`DIMOVERRIDE`](DIMOVERRIDE-Command) changes dimensions already drawn.

## Related

[`DIMSTYLE`](DIMSTYLE-Command) · [`DIMOVERRIDE`](DIMOVERRIDE-Command)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
