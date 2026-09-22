# Face Editor Workflow

## v0.01

The HTML5 editor is deliberately built around the executable data rather than bundling extracted Frontier graphics.

Workflow:

1. open `app/index.html`;
2. load the user's Amiga `Frontier` executable;
3. browse Bank A or Bank B using a 32-bit face seed;
4. inspect the assembled portrait;
5. choose a component category;
6. inspect the exact component record used by the current seed;
7. switch variants if required;
8. use the consistency-preview grid to inspect representative complete faces with that component locked.

The selected-component panel reports the table entry, bitmap file offset, source position, dimensions and planar payload size.

## Artist tools

v0.01 intentionally leaves artist tools disabled.

The intended next implementation is to reuse the resource-neutral indexed-raster drawing primitives already proven in the Indy Heat HTML5 editor, especially the shared geometry and brush code, rather than implementing pencil/line/shape/fill behaviour a second time.

The face resource differs from an Indy Heat layer in several important ways:

- each component is a small independent indexed raster;
- colour indexes are 0–15;
- index 0 must remain transparent for compositing;
- the component's dimensions and screen position are part of its bitmap record;
- fixed dimensions should be preserved during the first editing implementation.

## Consistency preview

There is no finite list of complete portraits to enumerate.

The face seed can independently select most component categories, so one edited component may be used by millions of possible portraits. The editor therefore generates representative complete faces with the selected component locked while varying the other selectors.

Later versions can add:

- a larger sample count;
- deterministic sample-set presets;
- user-chosen locked components;
- side-by-side before/after consistency comparison.

## Planned output

The bitmap payloads are not compressed.

For fixed-size editing, the final output path can therefore be direct:

1. preserve the pristine loaded executable;
2. encode edited 0–15 pixel indexes back into the original four bitplanes;
3. replace only the affected bitmap payload bytes;
4. validate that every changed range remains within the original record;
5. download the modified executable.

A WHDLoad override should only be introduced if later requirements make direct in-place replacement unsafe or if support for relocated/resized assets is required.
