# CENTERCROSSGAP (System Variable)

Sets the gap between the center cross and the extension lines of new center marks.

| | |
|---|---|
| **Type** | String |
| **Saved in** | Drawing |
| **Default** | 0.05x |
| **Since** | 0.9.8 |

## Values
| Value | Meaning |
|---|---|
| A positive number | A fixed gap length in drawing units. |
| A positive number followed by `x` | A factor of the circle or arc diameter, for example `0.05x`. The factor cannot be larger than 0.45. |
| ByLinetype | The gap follows the default factor of 0.05 times the diameter. |

## Notes
- Used by [`CENTERMARK`](CENTERMARK-Command). [`CENTERRESET`](CENTERRESET-Command) applies the current value to existing center marks.
- A value that does not match these forms is refused and asked for again.

## Related

[`CENTERCROSSSIZE`](CENTERCROSSSIZE-System-Variable) · [`CENTERMARKEXE`](CENTERMARKEXE-System-Variable) · [`CENTEREXE`](CENTEREXE-System-Variable) · [`CENTERMARK`](CENTERMARK-Command) · [`CENTERRESET`](CENTERRESET-Command)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
