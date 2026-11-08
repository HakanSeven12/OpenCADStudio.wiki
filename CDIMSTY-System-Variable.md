# CDIMSTY (System Variable)

Sets the current dimension style, used by new dimensions.

| | |
|---|---|
| **Type** | String |
| **Saved in** | Drawing |
| **Default** | Standard |
| **Since** | 0.1.3 |

## Values
The name of a dimension style that exists in the drawing.

## Notes
- Type `CDIMSTY` and then the style name, or `CDIMSTY name` in one line. `DIMCURRENT` does the same.
- A name that does not exist gives an error and keeps the current style.
- The dimension style list on the ribbon also sets it. [`DIMSTYLE`](DIMSTYLE-Command) manages the styles.

## Related

[`DIMSTYLE`](DIMSTYLE-Command)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
