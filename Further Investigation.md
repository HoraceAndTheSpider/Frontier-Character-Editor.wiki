# Further Investigation

Only genuinely unresolved reverse-engineering items are kept on this page.

## Special headgear control states

The secondary control word uses bits 1–2 for the special headgear path.

The masked value 6 is understood well enough to identify the third special headgear record and its bypass of normal upper-head composition.

The exact visual/runtime semantics of masked values 2 and 4 still need to be traced.

## Bank A hair variant 6

Bank A hair slot 6 contains table WORD `$884C`.

Using the normal signed-displacement interpretation does not resolve to a valid face bitmap record.

The editor deliberately treats this as unresolved rather than substituting another known hair record.

Further runtime or code tracing is needed to establish whether the slot is unreachable, intentionally special, corrupt in this executable, or interpreted through another path.

## Other Frontier executable revisions

The current layout is proven against the reference executable:

`ec97dbb2424a3b66509fc742d3c7960be223c2c12c86d7aa17960e4f0577231c`

Other Amiga Frontier revisions may retain the same face and palette structures, but this has not yet been verified.

A future compatibility pass could identify stable signatures around the face tables, palette tables and rendering routine instead of relying only on the known file offsets.
