# SAVETIME (System Variable)

Sets the automatic save interval in minutes; 0 turns automatic save off.

| | |
|---|---|
| **Type** | Integer |
| **Saved in** | Program settings |
| **Default** | 10 (minutes) |
| **Since** | 0.7.0 |

## Values
Any whole number of minutes from 0 up. 0 turns automatic save off. The slider in the Options dialog goes from 0 to 120.

## Notes
- At each interval, every drawing with unsaved changes is written as a `.sv$` recovery copy to the folder set by [`SAVEFILEPATH`](SAVEFILEPATH-System-Variable). Your drawing file itself is not changed.
- In the web version the copies are kept in the browser's storage instead.
- Set it in Options › Open and Save › Automatic save, or type `SAVETIME` and a value.

## Related

[`SAVEFILEPATH`](SAVEFILEPATH-System-Variable) · [`SAVE`](SAVE-Command) · [`QSAVE`](QSAVE-Command)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
