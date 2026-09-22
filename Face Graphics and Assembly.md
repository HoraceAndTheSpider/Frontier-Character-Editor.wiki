# Face Graphics and Assembly

## Conclusion

Frontier's Amiga portraits are not stored as complete faces. They are built at runtime from separate identi-kit bitmap components.

The supplied executable used for the current analysis has SHA-256:

`ec97dbb2424a3b66509fc742d3c7960be223c2c12c86d7aa17960e4f0577231c`

The face module is in executable hunk 7. The two component tables are:

| Bank | Hunk 7 offset | File offset |
|---|---:|---:|
| A | `$0F308` | `$644CC` |
| B | `$1094E` | `$65B12` |

Bank selection is seed bit 0: clear selects Bank A; set selects Bank B.

## Component tables

Each normal category has eight selector slots:

| Table offset from bank base | Component |
|---:|---|
| `-$40` | upper face / forehead / hairline |
| `-$30` | eyes / glasses / eyewear |
| `-$20` | left cheek / ear |
| `-$10` | right cheek / ear |
| `+$00` | lower face / chin |
| `+$10` | mouth |
| `+$20` | nose |
| `+$30` | neck / shoulders / clothing |
| `+$40` | hair / outer head outline |
| `+$50..+$54` | three special headgear records |

Each table word is a signed 16-bit displacement from that bank's table base to the bitmap record.

There are 149 valid table slots in the two banks, resolving to 84 unique bitmap records because many selector slots intentionally reuse the same artwork. One known entry is unresolved: Bank A hair variant 6 contains `$884C`, which does not resolve to a valid record under the otherwise consistent signed-displacement rule.

## Bitmap record

Each decoded bitmap record is:

```text
+0  WORD  x coordinate
+2  WORD  y coordinate
+4  WORD  width in 16-pixel words
+6  WORD  height in pixels
+8  ...   four bitplanes, plane-major
```

For a record of `width_words = N`:

- pixel width = `N × 16`;
- bytes per row per plane = `N × 2`;
- plane size = row bytes × height;
- payload size = plane size × 4.

The four planes reconstruct palette indexes 0–15. Index 0 is transparent/no-op during component composition.

The bitmap data is direct and uncompressed. A decode → encode round-trip reproduced all 149 valid table-slot payloads byte-for-byte.

## Normal face construction order

The routine draws normal components in this order:

1. hair / outer head;
2. upper face / hairline;
3. neck / shoulders / clothing;
4. left cheek / ear;
5. right cheek / ear;
6. lower face / chin;
7. mouth;
8. nose;
9. eyes / eyewear.

Later non-zero pixels overwrite earlier pixels. This is why the separate pieces interlock into a complete portrait.

## Seed selectors

The original routine repeatedly masks three selector bits and rotates the 32-bit seed. Expressed directly in terms of the original seed:

| Seed bits | Selection |
|---|---|
| `0` | face bank |
| `1–3` | hair / outer head |
| `5–7` | upper face / hairline |
| `8–10` | neck / clothing |
| `11–13` | both left and right cheek/ear |
| `14–16` | lower face / chin |
| `17–19` | mouth |
| `20–22` | nose |
| `23–25` | eyes / eyewear |
| `25–27` | automatic palette selection |

Bit 4 is not used by the normal component selectors.

The cheek halves are not independently randomised: both use the same three-bit selector.

This means Frontier has a combinatorial face generator, not a small finite catalogue of pre-assembled portraits. A chosen component can therefore occur in millions of complete faces.
