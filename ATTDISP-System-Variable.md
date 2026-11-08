# ATTDISP (System Variable)

Command that sets how block attributes are displayed in the drawing.

| | |
|---|---|
| **Type** | Command (sets ATTMODE) |
| **Saved in** | Drawing |
| **Default** | Normal |
| **Since** | 0.1.3 |

## Values
| Value | Meaning |
|---|---|
| Normal | Visible attributes are shown; invisible ones stay hidden |
| ON | All attributes are shown, including invisible ones |
| OFF | No attributes are shown |

## Notes
- The command asks "Enter attribute visibility setting [Normal/ON/OFF]". You can also type it in one line, for example `ATTDISP ON`.
- It stores the choice in [`ATTMODE`](ATTMODE-System-Variable) as 1 (Normal), 2 (ON) or 0 (OFF) and redraws the drawing.
- The attribute definitions themselves are not changed.

## Related

[`ATTMODE`](ATTMODE-System-Variable) · [`ATTMODE0`](ATTMODE0-System-Variable) · [`ATTMODE1`](ATTMODE1-System-Variable) · [`ATTMODE2`](ATTMODE2-System-Variable)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
