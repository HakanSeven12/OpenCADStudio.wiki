# INPUTSEARCHDELAY (System Variable)

Sets how long the command line waits after a key before it lists the matching commands.

| | |
|---|---|
| **Type** | Integer |
| **Saved in** | Program settings |
| **Default** | 300 (milliseconds) |
| **Since** | 2026.52.0 |

## Values
A whole number of milliseconds from 100 to 10000.

## Notes
- While you keep typing faster than the delay, the list stays closed; it opens once you pause. A longer delay keeps the list out of the way when you type command names from memory.
- Enter runs what you typed whether the list is open or not.

## Related

[`SHORTCUTMENUDURATION`](SHORTCUTMENUDURATION-System-Variable)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
