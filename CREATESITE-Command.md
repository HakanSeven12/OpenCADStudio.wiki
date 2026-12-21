# CREATESITE (Command)

Creates an empty site, the container that holds parcels, lot lines and feature lines.

| | |
|---|---|
| **Command** | `CREATESITE` |
| **Web app** | Available |
| **Since** | 2026.52.0 |

## Usage
1. `Press Enter to create the site or [Description]`: press Enter, or type `D` first and enter a description of the site.

## Notes
- The site is named `Site <n>`, one more than the sites the drawing has; when that name is taken the number counts on.
- Objects on one site interact: lot lines on a site make parcels with each other, and feature lines on a site must not cross. Put objects that should not interact on separate sites.
- The parcel and feature line commands can also make a new site from their own windows.

## Related

[`CREATEPARCELBYLAYOUT`](CREATEPARCELBYLAYOUT-Command) · [`CREATEPARCELFROMOBJECTS`](CREATEPARCELFROMOBJECTS-Command) · [`CREATEFEATURELINES`](CREATEFEATURELINES-Command) · [`CREATEGRADINGGROUP`](CREATEGRADINGGROUP-Command)

---
[Command Reference](Command-Reference) · [System Variables](System-Variables)
