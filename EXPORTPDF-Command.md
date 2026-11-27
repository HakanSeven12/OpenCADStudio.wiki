# EXPORTPDF (Command)

Exports the current layout or model space straight to a PDF file, using the current plot settings.

| | |
|---|---|
| **Command** | `EXPORTPDF` |
| **Aliases** | `EPDF` |
| **Web app** | In the web app the PDF is downloaded by the browser instead of saved to a folder you pick. |
| **Since** | 0.6.9 |

## Usage
1. Type `EXPORTPDF`, or choose **Export PDF** in the application menu.
2. In the save dialog, pick a file name and location.
3. The PDF is written. The command line shows `Exported: <path>`.

## Notes
- No plot dialog opens. The export uses the settings last chosen in the plot dialog (sheet, scale, plot style, and so on).
- If the plot settings name an output folder, the file goes there directly and no save dialog opens. When a file of that name is already there, the next free number is added (`plan-2.pdf`, `plan-3.pdf`, …), so earlier plots are kept.
- If "open when done" is set in the plot settings, the PDF opens in your viewer afterwards.
- Use [`PLOT`](PLOT-Command) when you want to change the settings first, and [`PUBLISH`](PUBLISH-Command) for several layouts in one PDF.

## Related

[`EXPORT`](EXPORT-Command) · [`EXPORTSVG`](EXPORTSVG-Command) · [`PLOT`](PLOT-Command) · [`PUBLISH`](PUBLISH-Command)

---
[Command Reference](Command-Reference) · [System Variables](System-Variables)
