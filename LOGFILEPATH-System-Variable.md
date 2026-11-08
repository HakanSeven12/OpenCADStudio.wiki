# LOGFILEPATH (System Variable)

Sets the folder that command line log files are written to.

| | |
|---|---|
| **Type** | String |
| **Saved in** | Program settings |
| **Default** | "" (the logs folder inside the settings folder) |
| **Since** | 2026.44.0 |

## Values
Any folder path. Type `.` to go back to the default folder. The folder is created when the first log file is written.

## Notes
- After a change, the next line starts a new log file in the new folder.
- Asked with no value, it shows the folder in use.

## Related

[`LOGFILEMODE`](LOGFILEMODE-System-Variable) · [`LOGFILEON`](LOGFILEON-Command) · [`LOGFILEOFF`](LOGFILEOFF-Command)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
