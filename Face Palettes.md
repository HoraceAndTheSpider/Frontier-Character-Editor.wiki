# Face Palettes

## Dynamic face-colour table

The face routine contains an eight-entry palette table at:

- hunk 7 + `$09990`;
- executable file offset `$5EB54`.

Each entry contains four 12-bit Amiga RGB words:

| Palette | Index 1 | Index 2 | Index 3 | Index 4 |
|---:|---:|---:|---:|---:|
| 0 | `$884` | `$662` | `$440` | `$220` |
| 1 | `$A44` | `$822` | `$600` | `$400` |
| 2 | `$EE4` | `$CC2` | `$990` | `$660` |
| 3 | `$AAA` | `$888` | `$666` | `$444` |
| 4 | `$888` | `$666` | `$444` | `$222` |
| 5 | `$C66` | `$A44` | `$722` | `$400` |
| 6 | `$4A4` | `$282` | `$060` | `$040` |
| 7 | `$66E` | `$44B` | `$229` | `$006` |

The routine loads one eight-byte entry and writes it to `A6+$3DDE`.

Elsewhere, complete 16-colour palette buffers are copied to `A6+$3DDC`, `A6+$3DFC` and neighbouring 32-byte blocks. Because `$3DDE` is two bytes after `$3DDC`, the face table specifically replaces palette indexes 1–4.

## Palette selector

After the component selections, the face routine chooses the dynamic palette as follows:

- if the secondary control word is zero: palette = seed bits 25–27;
- if the secondary control word is non-zero: palette = control-word bits 3–5.

This is implemented in the v0.01 browser app as `Auto` plus explicit Palette 0–7 overrides for comparison.

## Remaining palette work

The component bitmaps also use palette indexes 5–15.

The dynamic four-colour table does not define those colours. The complete face/station-screen palette load for indexes 5–13 has not yet been traced sufficiently to claim exact colours.

For v0.01:

- indexes 1–4 use the exact table above;
- indexes 5–13 use neutral reference greys solely to make the artwork readable;
- indexes 14/15 are displayed using the renderer's known dark-blue/grey conventions.

The hybrid preview is therefore useful for comparing dynamic face palettes and component consistency, but it is not yet a claim of complete in-game colour authenticity.
