# Face Graphics and Assembly

## Known executable

The analysed Amiga `Frontier` executable is 645,752 bytes.

SHA-256:

`ec97dbb2424a3b66509fc742d3c7960be223c2c12c86d7aa17960e4f0577231c`

The file is an AmigaOS HUNK executable. The face data discussed below is in hunk 7.

- Hunk 7 file base: `$551C4`
- Face module global pointer slot: `A6+$74`
- Face module entry: hunk 7 `+$985E`, file `$5EA22`
- Main normal face routine: hunk 7 `+$98A0`, file `$5EA64`

## Face banks

There are two component-table banks:

- Bank A: hunk 7 `+$0F308`, file `$644CC`
- Bank B: hunk 7 `+$1094E`, file `$65B12`

Seed bit 0 selects the bank.

Each table contains selectors for the same component groups:

| Relative table | Component |
| --- | --- |
| `-$40` | Upper face / forehead / hairline |
| `-$30` | Eyes / glasses / eyewear |
| `-$20` | Left cheek / ear |
| `-$10` | Right cheek / ear |
| `+$00` | Lower face / chin |
| `+$10` | Mouth |
| `+$20` | Nose |
| `+$30` | Neck / shoulders / clothing |
| `+$40` | Hair / outer head |
| `+$50/$52/$54` | Special headgear records |

Each normal selector table contains eight WORD entries. A table WORD is a signed 16-bit displacement from that bank's table base to the bitmap record.

Across both banks there are 149 valid selector slots resolving to 84 unique bitmap records. Re-use is intentional: several variants can point at the same underlying bitmap.

### Known anomaly

Bank A hair variant 6 contains `$884C`. Interpreted as the normal signed displacement it does not point to a valid face bitmap record. The editor treats this as unresolved rather than silently substituting another image.

## Bitmap record format

A component record is:

| Offset | Type | Meaning |
| --- | --- | --- |
| `+0` | WORD | X screen coordinate |
| `+2` | WORD | Y screen coordinate |
| `+4` | WORD | Width in 16-pixel words |
| `+6` | WORD | Height in pixels |
| `+8` | data | Four plane-major bitmap payloads |

The pixel width is `width_words × 16`.

Each component uses four Amiga bitplanes. For a pixel, the four plane bits form palette index 0–15:

`index = plane0 + plane1×2 + plane2×4 + plane3×8`

The payload is direct and uncompressed.

A decode → encode round-trip has reproduced the original payload bytes exactly for every valid face-table slot in the reference executable.

## Normal draw order

Normal portraits are assembled in this order:

1. Hair / outer head
2. Upper face / hairline
3. Neck / shoulders / clothing
4. Left cheek / ear
5. Right cheek / ear
6. Lower face / chin
7. Mouth
8. Nose
9. Eyes / eyewear

Index 0 acts as the component compositing/no-op colour. Later non-zero pixels overwrite earlier pixels.

## 32-bit face seed

Normal component selection is derived directly from the original 32-bit seed:

| Seed bits | Use |
| --- | --- |
| 0 | Face bank |
| 1–3 | Hair / outer head |
| 4 | Not used by the normal component selectors |
| 5–7 | Upper face / hairline |
| 8–10 | Neck / clothing |
| 11–13 | Left and right cheek/ear pair |
| 14–16 | Lower face / chin |
| 17–19 | Mouth |
| 20–22 | Nose |
| 23–25 | Eyes / eyewear |
| 25–27 | Dynamic palette when the secondary control word is zero |

The overlap at bit 25 is genuine: it contributes both to the eye selector and to the automatic palette selector.

The left and right cheek tables deliberately use the same three-bit selector, so they remain a matched pair.

## Secondary control word and headgear

The secondary control word affects palette selection and special headgear.

- Bits 3–5 can override the automatic dynamic palette choice.
- Bits 1–2 select the special headgear path.
- Control value 0 uses the normal head composition.
- A masked value of 6 selects the third special headgear record and bypasses the normal upper-head composition.

The exact rendering semantics for the intermediate masked values 2 and 4 remain unresolved.

## Direct write-back

Because the component payloads are uncompressed, existing fixed-size components can be patched directly.

The editor's B binary is the working copy. When a component is changed:

1. The edited 0–15 indexed pixels are encoded back into four bitplanes.
2. Only the existing bitmap payload bytes for that record are replaced.
3. The component header, dimensions and position remain unchanged.
4. Any selector entries that point at the same underlying record naturally see the same modified artwork.
5. The complete Frontier executable remains the same size.

This is why no WHDLoad redirection or graphics decompression is required for the current editing scope.

Resizing, relocating or adding records would require a different design and is deliberately not part of the current editor.
