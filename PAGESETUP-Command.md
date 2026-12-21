# PAGESETUP (Command)

<img src="images/icons/pagesetup.svg" width="32" alt="">

Opens the plot dialog for the current layout, where you set the printer, paper size, orientation, plot area, scale and plot style table.

| | |
|---|---|
| **Command** | `PAGESETUP` · `-PAGESETUP` |
| **Ribbon** | View tab › Plot panel; Layout tab › Plot panel |
| **Web app** | Available |
| **Since** | 0.1.2 |

## Usage
1. Switch to the layout or model space you want to set up.
2. Run the command. The plot dialog opens with the settings stored for that layout.
3. Change the settings you need.

## Notes
- Page setup and plotting share one dialog; [`PLOT`](PLOT-Command) opens the same dialog.
- In model space the Layout plot area is not offered; Window is used instead.
- `-PAGESETUP` manages named page setups on the command line (SAVE, APPLY, RENAME, LIST, DELETE).

## Related

[`PLOT`](PLOT-Command) · [`PRINTALL`](PRINTALL-Command) · [`MVSETUP`](MVSETUP-Command) · [`PLOTSTYLE`](PLOTSTYLE-Command)

---
[Command Reference](Command-Reference) · [System Variables](System-Variables)
