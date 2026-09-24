# Frontier Character Editor

This wiki records the reverse-engineered portrait data and the current editor workflow for the Amiga version of **Frontier: Elite II**.

## Main pages

- [[Face Graphics and Assembly]] — component banks, bitmap records, face seed selectors, draw order and binary patching.
- [[Face Palettes]] — fixed portrait palette, dynamic palette sets and Amiga RGB format.
- [[Face Editor Workflow]] — practical use of the browser editor.
- [[Further Investigation]] — unresolved reverse-engineering items only.

## Current status

The portrait graphics are stored as direct, uncompressed four-bitplane records. Existing components can therefore be edited within their original dimensions and written straight back into the Frontier executable.

The full normal portrait palette is understood: a fixed 16-colour base palette is loaded first, then palette indices 1–4 are replaced by one of eight dynamic four-colour sets.

The editor uses an A/B model so the retail/reference binary can remain available while an editable working binary is patched and exported.
