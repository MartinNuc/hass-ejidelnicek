# Brand assets

The integration's artwork lives in exactly one place:
`custom_components/ejidelnicek/brand/`. Home Assistant (2026.11+) shows it
once the integration is installed, the Marketplace and HACS use it for their
listings, and the brands site reads it from the latest GitHub release. There
is no separate submission to `home-assistant/brands` for a custom integration
any more.

## Files

| File | Size | Purpose |
| --- | --- | --- |
| `icon.png` | 256×256 | square icon |
| `icon@2x.png` | 512×512 | hDPI icon |
| `logo.png` | 865×256 | horizontal wordmark |
| `logo@2x.png` | 1730×512 | hDPI wordmark |

Changes to these files only reach the catalog with the next published
release, not with a push to `main`.

## Regenerating

The artwork is drawn programmatically rather than stored as a binary blob
nobody can edit, so it can be adjusted and rebuilt deterministically:

```bash
python tools/brand/generate_icon.py   # icon_256.png, icon_512.png
python tools/brand/generate_logo.py   # logo.png, logo@2x.png (needs icon_512.png)
```

Both need Pillow, which ships with the `dev` dependency group. Run them from
a scratch directory and copy the output into
`custom_components/ejidelnicek/brand/` (renaming `icon_256.png` to
`icon.png` and `icon_512.png` to `icon@2x.png`).

`generate_logo.py` renders "E-jídelníček" in Avenir Next Demi Bold and
asserts up front that the font actually carries every glyph it needs. That
guard exists because the first attempt used Arial Rounded Bold, which
silently rendered `č` as a tofu box — the font reported a width for the
missing glyph, so a width check alone did not catch it.

## The design

A white bowl of soup with three rising plumes of steam, on a warm amber
gradient. Soup is the one component every E-jídelníček canteen publishes for
every serving day, which makes it the most representative single symbol for
the menus this integration reads.
