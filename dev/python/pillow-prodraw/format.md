# Professional Draw format notes

Big-endian. Lengths are signed longs, 76800 to the inch, with y pointing down.
Angles are radians times 10000. Anything marked **?** is a guess.

This was worked out from sample files and from the code in PDraw 3.03 (511184
bytes, from [Aminet](https://aminet.net/package/gfx/edit/PDRAW3-303)). It was then checked against files PDraw made and pages it printed. Offsets
are into that file: 0x6f4cc writes a clip object, 0x39552 prints an object and
0x51dd6 prints a gradient. `pdpsprlg` is the PostScript prologue it sends.

## Clip files

`PDPF`, u32 file size, then chunks of tag, u32 length, data. Group markers have
length 0. A file is a palette followed by any number of named drawings:

    (COLR CNAM SRGB PYMC [YMCK] CFLG CSCR [FSCR])*  CFIN
    (CLIP CLNM VBOX DBOX  object*  OFIN)*           CLFN

    object: OBJ VBOX DBOX OFLG [LCOL] LINE [FCOL] FILL [[GCOL] GRAD] [STXT] DATA OEND

| Tag  | Data |
|------|------|
| CNAM | colour name, NUL terminated, padded to even |
| SRGB | 4 u16: R, G, B in 0-15, then 0 |
| PYMC | 4 u16: Y, M, C, K in 0-1023 |
| YMCK | as PYMC, with black separated out; not in 1.0 |
| CFLG | u16 flags: 2 = a spot colour, 8 = print PYMC or YMCK as they are instead of separating the black; others **?** |
| CSCR | u16 halftone angle, u16 density |
| FSCR | the same as two Motorola FFP floats; not in 1.0 |
| SCLF | s32 units per inch for x and y, when not 76800; scales geometry but not line widths. Written by Trace, which leaves out the boxes |
| VBOX | x0, y0, x1, y1 of what can be seen, roughly |
| DBOX | the same for the geometry including handles; DATA is relative to x0, y0. Rectangles can have half the line width added all round, and a space has a box but one point |
| OBJ  | `BEZ4`, `CIRC` or `GRID` |
| OFLG | u32 flags, below |
| LINE | u16 colour index, u8 style, u8 junk, u32 width, then pairs of dash and gap lengths: 1.0 writes the ones in use, later versions always 3, ended by a 0 dash |
| FILL | u16 colour index, u16 0 = none, 1 = solid or gradient |
| GRAD | u16 end colour, u16 1 = radial, 2 = linear, u16 steps, s16 centre x, y as -1000 to 1000 across DBOX, u32 angle |
| STXT | baseline start and end points, character code, one more byte **?** |
| LCOL, FCOL, GCOL | 14 bytes, a colour not in the palette: u8 R, G, B in 0-15, B again, 5 u16 of separations **?** |

PDraw's reader (0x70438, objects at 0x70c22) takes the chunks of a clip or object
in any order and skips unknown ones. If either box of an object is missing, DATA
is relative to the clip, not DBOX. A colour index that isn't in the palette is
black. A closed path's first and last knots share handles: the incoming one
from the last knot and the outgoing one from the first. An object of an unknown
type is kept, but draws nothing; a few real clips have some, with `OBJ ` as
their type.

A clip starts at 0, 0, so its boxes give its size. PDraw writes VBOX without the
handles, but doesn't mind if they're in it.

Soft-Logik's `Convert` finds the same points in every sample, apart from turning
ellipses into curves.

DATA for each kind of object:

- `BEZ4`: u16 count, then per knot three points: knot, incoming handle,
  outgoing handle. Closed paths repeat the first knot.
- `CIRC`: 7 longs: centre x, y, radius x, y, clockwise rotation, then the start
  and end of an arc. Printing ignores the arc.
- `GRID`: 4 corner points in order around the edge, then two u16 line counts,
  each including both edges: lines along the first side, then across it

Flags:

| Bit | Meaning |
|-----|---------|
| 0x10 | closed path |
| 0x20000, 0x8000 | one contour of a compound shape, such as a letter |
| 0x2000 | first contour |
| 0x400 | last contour |
| 0x8 | bitmap, with 0x4 too |
| 0x10000 | EPS drawing |
| 0x800 | has a shape |
| 0x1000 | in a group, with 0x4000 too; the shapes are still separate |
| 0x80 | locked |
| 0x100 | hidden, but only on the screen: it still prints |

These names come from a debugging routine left in PDraw (0x3d9e8). It checks for a
bitmap first, then a compound shape, an EPS drawing and a shape. A compound shape
runs from a first contour to a last one, and has the first one's fill and line.

Line styles are 0 mitred, 1 round joins and caps, 2 bevelled, 3 each segment
stroked by itself.

## Colour and font files

Colour lists are `PPCF`, u32 file size, COLR groups and CFIN.

Fonts (`.pdfont`) are `PDFF`, u32 file size, and then a clip per character with
no palette or DBOX. CLNM is the character code, VBOX the width, and y is 0 at the
baseline. Points are s16 rather than s32, at 4080 to the em. Some end with KRNP: u16
count, then 4 byte kerning pairs, which aren't used here. Colour lists aren't opened.

## Printing

- An object of an unknown type strokes whatever path was left over from the one
  before it, which is an accident of the PostScript and isn't copied here.
- PDraw 3.03 drops colours whose names repeat, so later ones print black. ExpertDraw
  wrote files like that. They keep their colours here.
- The fonts that came with 1.0 don't mark the contours of a letter as one shape, so
  3.03 fills in the holes, and so does this.
- Fills are even-odd. A compound shape is one path, painted with its first
  contour's fill and line.
- A width of 0 means no line.
- Gradients are at most 256 flat steps. Linear ones start at the left, or at the
  bottom for 90 degrees. Radial ones start at the furthest corner of DBOX. Both
  start with the FILL colour.

- Dashes on the edge of a shape are spaced a little differently when PDraw prints to
  a dot matrix printer. This follows its PostScript.

The junk byte in LINE is a bug: the writer copies two bytes from a one byte
field, so it picks up the top byte of the width.

## Documents

A document starts `08 08 09 vv`, a page file `vv 09 08 08`. Then comes a NUL
terminated `Professional Draw V1.0`, `V2.0` or `V3.03`, padding, and at 104 the
version again as a u16: 1015, 2001 or 3000.

| vv | Written by | Object, colour and page sizes |
|----|------------|-------------------------------|
| 0x0C | 1.0 | 104, 64, 86 |
| 0x0E | 2.0 | 154, 72, 86 |
| 0x0F | 3.03 | 198, 72, 102; given as 3 u32 at 106, then 12 zero bytes |

An alpha of 2.0 wrote `V1.1` with 0x0E, and PDraw 2.0 and 3.03 call those corrupt,
as it does files from 1.0.
Colours are 64 bytes as in 1.0. Objects are 146, with colours held in them: line
colour R, G, B at 62, fill colour at 76, fill at 88, line style at 89, width at 90
and flags at 120. Its "Make Compound Object" only makes a group.

A beta of 1.1 writes the same records as 1.0 and calls them `V1.0`.

The rest is chunks of tag, u32 length, data, and a u32 checksum that the length
includes. The checksum is the sum of every byte since the header, as signed
bytes, including the tags, lengths and earlier checksums. The data is copies of
the program's structs, with stale pointers and leftover memory.

    PENV PDOC  page  page*  PBMG*  checksum
    PPNV page PBMG* checksum                  in a page file
    page: PPAG (PBOX [PSGR | PEPS])*

The first page is the artboard around the others. It isn't counted in PDOC and
never prints.

| Tag  | Data |
|------|------|
| PENV | settings, then at 332 (1.0), 370 (2.0) or 452 (3.03) a u16 count of colours, the colours, and more settings |
| PPNV | u16 count of colours, the colours, u16 bitmap count |
| PDOC | 258 bytes with the title at 4, u16 revision at 88, author at 90, comment at 170, and dates created and saved at 250 and 254 as u32 seconds since 1978, u16 page count, u16 bitmap count |
| PPAG | page struct with u16 number at 12, width at 14, height at 18, then 4 margins; u16 object count |
| PBOX | object struct |
| PSGR | geometry, if flag 0x800 is set |
| PEPS | 536 bytes naming an EPS file at 16, with its rotation at 528 as for a bitmap, if flag 0x10000 is set and 0x800 isn't |
| PBMG | 300 bytes naming a bitmap file at 44, the u32 at 100 of the object that shows it at 28, with its width and height in pixels as u32 at 2 and 6, used by objects with flag 0x8 |

Colour: name at 14, u16 R, G, B in 0-15 at 46.

Object, where fields work as in clips unless noted:

| Offset | Field |
|--------|-------|
| 12 | VBOX |
| 28 | DBOX |
| 44 | u32 group number, then u32 place in the group, as 3.03 writes them |
| 64 | u8 fill: 0 none, 1 solid, 2 gradient |
| 65 | u8 line style |
| 66 | u32 line width |
| 72 | 3 pairs of dash and gap lengths |
| 72 | for a bitmap: scale across and down as Motorola floats, where 1 is 75 pixels to the inch |
| 88 | clockwise rotation of a bitmap about the middle of DBOX in radians, as a Motorola float; 3.x only |
| 96 | u32 flags |
| 104, 120, 154 | line, fill and gradient colours: s16 index, then u8 R, G, B; -1 = not in the palette |
| 136 | baseline start and end |
| 152 | character code |
| 170 | u8 gradient kind |
| 172 | s16 centre x, y |
| 176 | s16 gradient angle in tenths of a degree |
| 178 | u16 gradient steps |
| 182 | object name, 16 bytes; 3.x only |

The gradient fields, from 154, are only in 3.x. Before that, blends were drawn as
separate objects. Version 1 objects stop at 104, and have u16 line and fill colour
indexes at 60 and 62.

Version 1 leaves its first nine colours out of the palette: Black, Grey 87%, 73%,
60%, 47%, 33%, 20%, 7% and White, at levels 0, 2, 4, 6, 8, 10, 12, 14 and 15. PDraw
3.03 has "Grey 07%" instead, so it prints Grey 7% as the magenta that's in its place.
The German version calls black and white "Schwarz" and "Weiß", which 3.03 in English
doesn't know, so it prints them in other colours. Its names for the greys are **?**

PSGR: u16 7 = ellipse, 8 = Bezier, 9 = grid, u16 knot count, geometry as in clip
DATA without its count, then 32 byte names of the line and fill colours, and in
3.x the gradient colour. 3.03 leaves that last name out of the length, so work
the size out instead. Colours are found by name; the indexes can be out of date.
