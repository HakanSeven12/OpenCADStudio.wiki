# DYNPROMPT (System Variable)

Sets whether Dynamic Input shows command prompts and typed input at the crosshairs.

| | |
|---|---|
| **Type** | Integer (0–1) |
| **Saved in** | Program settings |
| **Default** | 1 (At the crosshairs) |
| **Since** | 2026.52.0 |

## Values
| Value | Meaning |
|---|---|
| 0 | Prompts stay on the command line; the crosshairs show them only while the command line is hidden. |
| 1 | The current prompt, what is typed and the first matching command names show at the crosshairs. |

## Notes
- A click on a name in the list runs that command. The list holds its place while the pointer is on it or next to it, and follows the crosshairs again when the pointer moves away.
- A click in the drawing closes the list and picks nothing. What is typed stays, and the next letter opens the list again.

## Related

[`DYNMODE`](DYNMODE-System-Variable) · [`DYNPIVIS`](DYNPIVIS-System-Variable) · [`DYNPIFORMAT`](DYNPIFORMAT-System-Variable) · [`DYNPICOORDS`](DYNPICOORDS-System-Variable)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
