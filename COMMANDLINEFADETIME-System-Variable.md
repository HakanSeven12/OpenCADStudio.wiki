# COMMANDLINEFADETIME (System Variable)

Sets how long history lines stay visible above the command line before they fade out.

| | |
|---|---|
| **Type** | Integer |
| **Saved in** | Program settings |
| **Default** | 3000 (milliseconds) |
| **Since** | 2026.36 |

## Values
An integer from 0 to 60000, in milliseconds. 0 hides the temporary history lines.

## Notes
- Type `COMMANDLINEFADETIME` to be asked for a value, or use [`SETVAR`](SETVAR-Command).

## Related

[`CLIPROMPTLINES`](CLIPROMPTLINES-System-Variable) · [`COMMANDLINEOPACITY`](COMMANDLINEOPACITY-System-Variable) · [`COMMANDLINE`](COMMANDLINE-Command)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
