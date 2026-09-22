# Further Investigation

Only unresolved work belongs on this page.

## Full face-screen palette

Trace the complete palette state used when identi-kit portraits are displayed, particularly palette indexes 5–13. The eight dynamic colour sets for indexes 1–4 are already resolved and should not be re-investigated.

## Special headgear control states

The secondary control word uses bits 1–2 to distinguish three special headgear records.

State `6` clearly selects the third special record before skipping the normal hair/upper-face draw. States `2` and `4` skip the normal upper-head pieces and later execute additional handling based on the corresponding special record. The exact semantics of that later call still need runtime/static confirmation.

Until resolved, the browser editor displays the decoded special bitmap as a useful preview but does not claim exact runtime equivalence for those two states.

## Other Frontier executable revisions

The current offsets are proven only for the supplied executable with SHA-256:

`ec97dbb2424a3b66509fc742d3c7960be223c2c12c86d7aa17960e4f0577231c`

Investigate whether other Amiga revisions retain identical face tables or require signature-based discovery.

## Editing pass

Port/adapt the proven indexed-raster artist tools from the Indy Heat project:

- pencil/freehand;
- line;
- rectangle / filled rectangle;
- ellipse / filled ellipse;
- curve;
- free-form shape;
- fill;
- colour pick;
- undo/revert.

Keep the first implementation fixed-size and 4-bit indexed.

## Modified executable export

Once live editing exists, add direct executable export from a pristine source copy and verify changed ranges against the original record payloads.

Only investigate WHDLoad replacement if direct in-place patching stops being sufficient.
