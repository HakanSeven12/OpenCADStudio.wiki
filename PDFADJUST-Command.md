# PDFADJUST (Command)

Adjusts the fade, contrast and monochrome display of PDF underlays.

| | |
|---|---|
| **Command** | `PDFADJUST` |
| **Web app** | Available |
| **Since** | 2026.39 |

## Usage
1. Select the PDF underlay. You can select more than one.
2. Enter an option, **Fade**, **Contrast** or **Monochrome**.
3. For **Fade** or **Contrast**, enter a value from 0 to 100. For **Monochrome**, answer **Yes** or **No**.

## Options
| Option | What it does |
|---|---|
| **Fade** (`F`) | How faded the underlay is drawn, 0 to 100. |
| **Contrast** (`C`) | The underlay's contrast, 0 to 100. |
| **Monochrome** (`M`) | Draws the underlay in black and white (**Yes**) or in its own colours (**No**). |

## Notes
- The option and the values offered as defaults are the last ones you used in the session.
- The change applies to every selected underlay as one undo step.
- [`ADJUST`](ADJUST-Command) does the same for raster images and other underlay types.

## Related

[`ADJUST`](ADJUST-Command) · [`PDFATTACH`](PDFATTACH-Command) · [`PDFCLIP`](PDFCLIP-Command) · [`PDFIMPORT`](PDFIMPORT-Command)

---
[Command Reference](Command-Reference) · [System Variables](System-Variables)
