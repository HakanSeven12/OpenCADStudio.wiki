# PRINTALL (Command)

<img src="images/icons/plot.svg" width="32" alt="">

Opens the Print All dialog, which outputs several paper layouts at once to one multi-page PDF or to the printer.

| | |
|---|---|
| **Command** | `PRINTALL` |
| **Ribbon** | Layout tab › Plot panel |
| **Web app** | Print opens a PDF of the chosen layouts in a browser tab, for the browser's print dialog; there are no system printers. |
| **Since** | 0.9.3 |

## Usage
1. Run the command. The dialog lists every paper layout of the drawing, all ticked.
2. Untick the layouts you do not want. **Select all** and **Select none** help.
3. Optionally click **Options…** to set plot settings for the whole batch.
4. Click **PDF** to save one multi-page PDF, or **Print** to send the layouts to the printer.

## Notes
- Each layout is output with its own page setup, unless you set shared settings with **Options…**.
- The Model tab is not listed.
- The dialog shows the printer that will be used.
- The result, or any error, is reported on the command line.

## Related

[`PUBLISH`](PUBLISH-Command) · [`PLOT`](PLOT-Command) · [`PAGESETUP`](PAGESETUP-Command) · [`PRINTERS`](PRINTERS-Command)

---
[Command Reference](Command-Reference) · [System Variables](System-Variables)
