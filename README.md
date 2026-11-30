# Fraunces Straight

Fraunces Straight is a modified version of [Fraunces](https://github.com/undercasetype/Fraunces) by Undercase Type (Phaedra Charles and Flavia Zimbardi), released under the SIL Open Font License 1.1.

## What differs from Fraunces

- The lowercase **f** and **j** and the uppercase **J** have straight stems. In Fraunces these stems bend in an S-curve; here the hook or ball hangs from a straight stem (vertical in the Roman, following the slant in the Italic).
- The **fi** and **ffi** ligatures use a dotless i, so the f's ball takes the place of the dot.
- Kerning around f, j and J has been reworked for the new shapes, and kerning is now built from each master's `kerning.plist` so every static font gets kerning interpolated for its own weight and optical size.
- The Italic dotless ı has its contour direction corrected.

These modifications (outline changes, kerning, build fixes and renaming) were made with [Claude Code](https://claude.com/claude-code).

## Download

Get the fonts from the [Releases](https://github.com/apastuszak/Fraunces/releases) page, or use the files in [`fonts/`](fonts).

| Folder | Contents |
| --- | --- |
| `fonts/variable/` | Variable fonts, Roman and Italic |
| `fonts/ttf/`, `fonts/otf/` | Static fonts: 9pt, 72pt and 144pt optical sizes; Sharp, Soft and SuperSoft; Thin to Black; Roman and Italic. TTFs are hinted with ttfautohint. |
| `fonts/webfonts/` | WOFF2 versions of the static and variable fonts |

## Variable axes

| Axis | Tag | Range | Default |
| --- | --- | --- | --- |
| Optical Size | `opsz` | 9 to 144 | 9 |
| Weight | `wght` | 100 to 900 | 900 |
| Softness | `SOFT` | 0 to 100 | 0 |
| Wonky | `WONK` | 0 to 1 | 1 |

## Building the fonts

Sources are UFOs and designspaces in `sources/Roman` and `sources/Italic`. The build uses [gftools builder](https://github.com/googlefonts/gftools) with the configuration in `build.yaml`.

Set up a virtual environment and install the dependencies (once):

```bash
python3 -m venv venv
source venv/bin/activate
pip install -U -r requirements.txt
```

Build all fonts into `fonts/` (this deletes and regenerates the folder):

```bash
make build
```

Run Font Bakery checks on the variable fonts (report written to `fontbakery/`):

```bash
make checks
```

## License

This Font Software is licensed under the SIL Open Font License, Version 1.1. See [OFL.txt](OFL.txt).

Copyright 2020 The Fraunces Project Authors (github.com/undercasetype/Fraunces).
