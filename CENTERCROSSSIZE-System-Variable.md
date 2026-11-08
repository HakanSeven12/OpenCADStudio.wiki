# CENTERCROSSSIZE (System Variable)

Sets the size of the center cross of new center marks.

| | |
|---|---|
| **Type** | String |
| **Saved in** | Drawing |
| **Default** | 0.1x |
| **Since** | 0.9.8 |

## Values
| Value | Meaning |
|---|---|
| A positive number | A fixed cross size in drawing units. |
| A positive number followed by `x` | A factor of the circle or arc diameter, for example `0.1x`. |
| ByLinetype | The size follows the default factor of 0.1 times the diameter. |

## Notes
- Used by [`CENTERMARK`](CENTERMARK-Command). [`CENTERRESET`](CENTERRESET-Command) applies the current value to existing center marks.
- A value that does not match these forms is refused and asked for again.

## Related

[`CENTERCROSSGAP`](CENTERCROSSGAP-System-Variable) · [`CENTERMARKEXE`](CENTERMARKEXE-System-Variable) · [`CENTEREXE`](CENTEREXE-System-Variable) · [`CENTERMARK`](CENTERMARK-Command) · [`CENTERRESET`](CENTERRESET-Command)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
