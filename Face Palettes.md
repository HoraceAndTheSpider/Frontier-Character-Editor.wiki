# Face Palettes

## Runtime model

Normal faces use a 16-colour Amiga palette.

The game loads a fixed 16-colour portrait palette, then the face routine replaces palette indices 1–4 with one of eight dynamic four-colour sets.

This explains why the face graphics themselves use indices across the full 0–15 range while hair, clothing and other accents can change independently of the main skin-tone ramp.

## Fixed 16-colour portrait palette

The base palette is stored at file offset:

`$87878`

The 16 Amiga 12-bit RGB WORDs are:

| Index | Amiga RGB | Web RGB | Notes |
| ---: | ---: | ---: | --- |
| `$0` | `$000` | `#000000` | Component transparency/no-op |
| `$1` | `$F33` | `#FF3333` | Replaced dynamically during face rendering |
| `$2` | `$811` | `#881111` | Replaced dynamically |
| `$3` | `$600` | `#660000` | Replaced dynamically |
| `$4` | `$500` | `#550000` | Replaced dynamically |
| `$5` | `$410` | `#441100` | Fixed |
| `$6` | `$520` | `#552200` | Fixed |
| `$7` | `$741` | `#774411` | Fixed |
| `$8` | `$952` | `#995522` | Fixed |
| `$9` | `$A74` | `#AA7744` | Fixed |
| `$A` | `$C96` | `#CC9966` | Fixed |
| `$B` | `$EB9` | `#EEBB99` | Fixed |
| `$C` | `$FEC` | `#FFEECC` | Fixed |
| `$D` | `$87C` | `#8877CC` | Fixed |
| `$E` | `$549` | `#554499` | Fixed |
| `$F` | `$AAA` | `#AAAAAA` | Fixed |

Indices `$5`–`$C` form the main brown-to-cream facial shading ramp.

The editor permits B-binary editing of indices `$5`–`$C`. Indices `$0`, `$1`–`$4` and `$D`–`$F` are currently locked.

## Dynamic palette table

The eight exact four-colour sets are stored at:

- hunk 7 `+$09990`
- file `$5EB54`

Each set replaces palette indices 1–4.

| Palette | Editor name | Index 1 | Index 2 | Index 3 | Index 4 |
| ---: | --- | ---: | ---: | ---: | ---: |
| 0 | Khaki | `$884` | `$662` | `$440` | `$220` |
| 1 | Red | `$A44` | `$822` | `$600` | `$400` |
| 2 | Yellow | `$EE4` | `$CC2` | `$990` | `$660` |
| 3 | Grey | `$AAA` | `$888` | `$666` | `$444` |
| 4 | Dark Grey | `$888` | `$666` | `$444` | `$222` |
| 5 | Pink | `$C66` | `$A44` | `$722` | `$400` |
| 6 | Green | `$4A4` | `$282` | `$060` | `$040` |
| 7 | Blue | `$66E` | `$44B` | `$229` | `$006` |

## Palette selection

If the secondary control word is zero, the dynamic palette number comes from original seed bits 25–27.

If the secondary control word is non-zero, bits 3–5 of that word select the palette instead.

The face routine writes the four selected WORDs to `A6+$3DDE`.

The full runtime palette begins at `A6+$3DDC`, so this write replaces indices 1–4 only.

## Amiga colour format

Frontier uses normal 12-bit Amiga RGB colour WORDs:

`$RGB`

Each channel is a 4-bit value from 0 to 15.

For browser display, a nibble can be expanded to 8-bit RGB by multiplying it by 17. For example:

`$C96` → `(12×17, 9×17, 6×17)` → `#CC9966`

The editor palette controls therefore retain the native 0–15 channel limits rather than introducing colours the Amiga palette cannot represent.

## Palette write-back

Changes to editable palette entries are written directly into binary B at the existing base-palette table.

Only the selected 16-bit palette WORD is changed. Binary A remains untouched.

The dynamic 1–4 palette sets are currently treated as game-controlled data and are not edited through the normal fixed-palette controls.
