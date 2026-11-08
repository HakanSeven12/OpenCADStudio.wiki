# CENTERMARKEXE (System Variable)

Controls whether new center marks get extension lines.

| | |
|---|---|
| **Type** | On/Off (0/1) |
| **Saved in** | Drawing |
| **Default** | 1 (On) |
| **Since** | 0.9.8 |

## Values
| Value | Meaning |
|---|---|
| 0 (OFF) | New center marks show only the center cross. |
| 1 (ON) | New center marks also get extension lines. |

## Notes
- You can type 0, 1, ON or OFF.
- Used by [`CENTERMARK`](CENTERMARK-Command). [`CENTERRESET`](CENTERRESET-Command) applies the current value to existing center marks.

## Related

[`CENTEREXE`](CENTEREXE-System-Variable) · [`CENTERCROSSSIZE`](CENTERCROSSSIZE-System-Variable) · [`CENTERCROSSGAP`](CENTERCROSSGAP-System-Variable) · [`CENTERMARK`](CENTERMARK-Command) · [`CENTERRESET`](CENTERRESET-Command)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
