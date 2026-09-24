# Face Editor Workflow

## Purpose

The editor is intended for improving the existing Frontier portrait artwork while staying within the original game's limits.

It does not currently resize components, add new component records or change portrait layout.

## Loading Frontier

The editor can attempt to load the repository copy at:

`whdload/data/game/Frontier`

When automatic loading is unavailable, use the A/B load buttons or drop zones.

The first binary loaded while both slots are empty fills both slots.

### A and B

- **A** is the reference copy and is read-only.
- **B** is the working copy and is the only binary modified by the artist tools and palette editor.
- **View A** shows the reference artwork.
- **Edit B** returns to the editable working artwork.
- **Restore B from A** replaces the complete B working binary with a fresh copy of A.
- **Download B** saves the complete modified Frontier executable.

This allows the retail faces to remain available for A/B comparison while a separate edited binary is developed.

## Selecting a face and component

The left panel provides:

- face bank;
- 32-bit face seed;
- Previous / Random / Next;
- display palette;
- component type;
- component variant.

Changing the component variant is immediate.

The selected component becomes the central editing surface. The complete assembled face remains visible as a smaller preview on the right.

The consistency preview shows representative generated faces with the selected component locked while the other component selectors vary. This is intended to help an artist check whether one mouth, nose, eye set, hair piece and so on remains visually consistent across different generated faces.

## Artist tools

The central component editor uses indexed pixels 0–15.

Available drawing tools include:

- Pencil / freehand
- Straight line
- Rectangle and filled rectangle
- Ellipse and filled ellipse
- Three-click curve
- Free-form polygon
- Fill
- Colour pick

Standard square and circular brushes are available at different sizes.

Captured brushes can be picked up from the component using rectangle, ellipse, multi-edge or traced selection. Captured brushes can be rotated, flipped, saved and loaded using the IHBR v1 brush format.

There is no custom brush library or Brush Manager in this editor.

## Undo and component restore

**Undo** reverses recent edits to the selected component.

**Revert component** restores that component from the current B baseline/reference state used by the editor.

For a complete return of the working binary, use **Restore B from A**.

## Transparency

Two separate ideas are involved:

- Frontier component index 0 is the game's actual compositing/no-op index.
- The editor's brush-transparency index is a user-selectable colour used when capturing and stamping custom brushes.

Right-clicking a palette swatch selects the editor brush-transparency index.

Pixels matching that colour are ignored when a custom brush is captured. This does not make that palette index transparent in Frontier itself.

## Zoom and viewport

The component editor supports zoom from 100% to 1600%.

With **Fixed viewport** enabled, the editing window can retain its own size while the component is zoomed. Scroll around the enlarged bitmap rather than allowing the whole page layout to grow with it.

## Display palettes

The display palette control can use the runtime-selected palette or one of the eight named dynamic sets:

0. Khaki
1. Red
2. Yellow
3. Grey
4. Dark Grey
5. Pink
6. Green
7. Blue

The complete fixed palette is described on [[Face Palettes]].

## Fixed palette editing

Palette indices `$5`–`$C` can be modified in B.

The selected colour is shown as a native Amiga `$RGB` WORD. R, G and B controls each use values 0–15.

The colour picker is a convenience control but the resulting value is still constrained to Amiga 12-bit RGB precision.

Indices `$0`, `$1`–`$4` and `$D`–`$F` are locked in the current editor.

## Component PNG exchange

The selected component can be exported as an indexed PNG.

The export uses:

- the component's exact pixel dimensions;
- indexed colour rather than an RGBA conversion;
- Frontier indices 0–15;
- index 0 as the transparent PNG entry.

PNG import is intentionally strict:

- the image must be indexed-colour;
- the dimensions must exactly match the selected component;
- the actual pixel data must use only indices 0–15;
- indices are preserved directly rather than nearest-colour remapped.

This allows an artist to work in a suitable external indexed-pixel editor without the browser silently changing game colour indices.

## Writing changes back

A committed component edit is encoded immediately into B's existing four-bitplane payload.

Editable fixed-palette changes are likewise written into B's existing palette table.

No compression or repacking step is required for these operations.

**Download B** therefore produces a complete modified Frontier executable ready for normal testing.

## Hosting note

When hosted from GitHub/GitHack, branch-based pages can occasionally be cached by the CDN or browser. If the visible version appears behind the repository version, force-refresh the page or use a URL tied to a specific commit while testing.
