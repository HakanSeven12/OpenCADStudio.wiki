# OPTIONS (Command)

Opens the Options dialog, where you set program preferences.

| | |
|---|---|
| **Command** | `OPTIONS` |
| **Ribbon** | Manage tab › Application panel |
| **Web app** | The Graphics tab is not available in the web app. |
| **Since** | 0.1.0 |

## Usage
1. Run the command. The Options dialog opens.
2. Pick a tab and change the settings.

The tabs are **General**, **Files**, **Open and Save**, **Display**, **Drafting**, **3D Modeling**, **Selection**, **User Preferences** and **Graphics**.

## Notes
- The graphics backend is chosen on the Graphics tab.
- The default template used by [`QNEW`](QNEW-Command) is set on the Files tab.
- The Open and Save tab selects Preserve, Structured-by-type, or Flat packages for [`ETRANSMIT`](ETRANSMIT-Command) and [`ARCHIVE`](ARCHIVE-Command).

## Related

[`DSETTINGS`](DSETTINGS-Command) · [`OSNAP`](OSNAP-Command) · [`UNITS`](UNITS-Command)

---
[Command Reference](Command-Reference) · [System Variables](System-Variables)
