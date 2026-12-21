# AUTOCOMPLETEMODE (System Variable)

Turns the list of matching commands under the command line on or off.

| | |
|---|---|
| **Type** | Integer |
| **Saved in** | Program settings |
| **Default** | 5 (On) |
| **Since** | 2026.52.0 |

## Values
| Value | Meaning |
|---|---|
| 0 | Off: a typed command name or alias runs as typed, with no list |
| 5 | On: matching commands and drawing names are listed as you type |

## Notes
- Any value with bits 1 and 4 set turns the list on; any other value turns it off. Reading the variable gives 0 or 5.
- The command-line setting in the [`OPTIONS`](OPTIONS-Command) window sets it too.

## Related

[`INPUTSEARCHDELAY`](INPUTSEARCHDELAY-System-Variable)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
