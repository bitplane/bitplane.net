<a id="pillow_wmf"></a>

# pillow\_wmf

WMF and EMF codecs, GDI recording and Pillow loading with an RGB raster backend.

<a id="pillow_wmf.winfnt"></a>

# pillow\_wmf.winfnt

Windows font resources: ``.fnt`` fonts and the NE ``.fon`` modules holding them.

The FNT layout is the Windows 3.0 font file format. Versions 2.0 and 3.0
raster fonts decode to row-major glyph bitmaps. Vector fonts decode to
strokes: each glyph is a run of signed byte pairs, each a move from the
previous point (starting at the cell's top left, y down), drawn unless the
byte 0x80 precedes it; the character table holds each glyph's data offset
(from the glyph data) and, unless the font is fixed pitch, its width. Version
1.0 raster fonts, and version 3.0 colour or ABC-spaced fonts, parse their
header but refuse glyph decoding.

A ``.fon`` file is a 16-bit NE module whose ``RT_FONT`` resources are FNT
fonts; a bare ``.fnt`` file is a single font.

<a id="pillow_wmf.winfnt.BitmapGlyph"></a>

## BitmapGlyph Objects

```python
@dataclass(frozen=True)
class BitmapGlyph()
```

One cell-high glyph: ``rows`` holds ``height`` MSB-first rows of ``stride`` bytes.

<a id="pillow_wmf.winfnt.VectorGlyph"></a>

## VectorGlyph Objects

```python
@dataclass(frozen=True)
class VectorGlyph()
```

A vector glyph: its advance and polylines of cell points (x right, y down from the top).

<a id="pillow_wmf.winfnt.decode_strokes"></a>

#### decode\_strokes

```python
def decode_strokes(data: bytes) -> tuple[tuple[tuple[int, int], ...], ...]
```

Polylines from relative moves; a pen-up byte makes the next move start a new polyline.

<a id="pillow_wmf.winfnt.FntFont"></a>

## FntFont Objects

```python
@dataclass(frozen=True)
class FntFont()
```

One font resource. Byte codes ``first_char``..``last_char`` index ``glyphs``.

``default_char`` and ``break_char`` are relative to ``first_char``, as stored.

<a id="pillow_wmf.winfnt.FntFont.glyph"></a>

#### glyph

```python
def glyph(code: int) -> BitmapGlyph | VectorGlyph
```

The glyph for a byte code; codes outside the font draw the default character.

<a id="pillow_wmf.winfnt.read_fnt"></a>

#### read\_fnt

```python
def read_fnt(data: bytes) -> FntFont
```

Parse one FNT resource; raster glyphs of versions 2.0 and 3.0 are decoded.

<a id="pillow_wmf.winfnt.fon_resources"></a>

#### fon\_resources

```python
def fon_resources(data: bytes) -> tuple[bytes, ...]
```

The raw RT_FONT resources of an NE font module, in resource-table order.

<a id="pillow_wmf.winfnt.read_fon"></a>

#### read\_fon

```python
def read_fon(data: bytes) -> tuple[FntFont, ...]
```

Every font resource of an NE font module, in resource-table order.

<a id="pillow_wmf.winfnt.read_fonts"></a>

#### read\_fonts

```python
def read_fonts(data: bytes) -> tuple[FntFont, ...]
```

The fonts of a ``.fon`` module or a bare ``.fnt`` file.

<a id="pillow_wmf.objects"></a>

# pillow\_wmf.objects

Immutable GDI inputs, independent of metafile record layouts.

<a id="pillow_wmf.objects.EncodedText"></a>

## EncodedText Objects

```python
@dataclass(frozen=True)
class EncodedText()
```

Text bytes decoded with the selected font and code-page environment.

Explicit advances retain source-byte indexing until decoding determines
character spans and the environment's spacing convention.

<a id="pillow_wmf.objects.GlyphIndices"></a>

## GlyphIndices Objects

```python
@dataclass(frozen=True)
class GlyphIndices()
```

Font-local glyph IDs; advances index glyphs, not encoded bytes.

<a id="pillow_wmf.objects.UnicodeText"></a>

## UnicodeText Objects

```python
@dataclass(frozen=True)
class UnicodeText()
```

UTF-16 text, as ExtTextOutW receives it.

``text`` holds one character per UTF-16 code unit, so a supplementary
character is a surrogate pair; explicit advances index code units.

<a id="pillow_wmf.objects.EncodedFaceName"></a>

## EncodedFaceName Objects

```python
@dataclass(frozen=True)
class EncodedFaceName()
```

A legacy face name decoded using the caller's ANSI environment.

<a id="pillow_wmf.objects.RegionGeometry"></a>

## RegionGeometry Objects

```python
@dataclass(frozen=True)
class RegionGeometry()
```

Logical rectangles; empty geometry is a valid empty region.

<a id="pillow_wmf.objects.BitmapData"></a>

## BitmapData Objects

```python
@dataclass(frozen=True)
class BitmapData()
```

Encoded bitmap bytes, not decoded or certified as renderable.

<a id="pillow_wmf.environment_codepages"></a>

# pillow\_wmf.environment\_codepages

Native Windows OEM/Mac mapping additions to Python codecs.

Byte tables preserve vendor/private-use values without normalization.
The three full upper-half tables cover pages without a matching Python codec.
Regressions fingerprint every byte against the native NLS probe.

<a id="pillow_wmf.environment_codepages.decode_environment"></a>

#### decode\_environment

```python
def decode_environment(data, codepage)
```

Decode a verified, single-byte legacy environment page.

<a id="pillow_wmf.wingdings"></a>

# pillow\_wmf.wingdings

Wingdings bytes mapped to Unicode character identities, not matching outlines.

Source: Unicode/WG2 N4363, mapping appendix:
https://www.unicode.org/wg2/docs/n4363.pdf
Rows start at byte 0x20. Zero marks an undefined/unencoded character; notably
0xFF is the Windows logo, not a Unicode symbol. Space is preserved separately
from the reference's printable-symbol repertoire.

<a id="pillow_wmf.wingdings.decode_wingdings"></a>

#### decode\_wingdings

```python
def decode_wingdings(data)
```

Preserve one character per byte, including supplementary-plane symbols.

<a id="pillow_wmf.stroke"></a>

# pillow\_wmf.stroke

Solid GDI strokes: realized polygonal pens and cosmetic grid lines.

The pen is realized once from the mapping. Every wide segment then uses the
same support-vertex sweep, independent of its slope or the mapping scale.

<a id="pillow_wmf.stroke.realize_pen"></a>

#### realize\_pen

```python
def realize_pen(width: int,
                scale_x=1,
                scale_y=1,
                *,
                geometric=False) -> PenGeometry
```

Realize CreatePen width in device space, including the hairline rule.

<a id="pillow_wmf.stroke.ellipse_pen"></a>

#### ellipse\_pen

```python
def ellipse_pen(first: Point, second: Point) -> PenGeometry
```

A cubic elliptical pen on two 28.4 radius vectors, counter-clockwise.

The semicircle runs from ``first`` through ``second`` to ``-first``. Both
quarters are flattened outward from the ``first`` axis, the second one
reversed into place, so the pen is symmetric about that axis.

<a id="pillow_wmf.stroke.realize_transformed_pen"></a>

#### realize\_transformed\_pen

```python
def realize_transformed_pen(width: int,
                            mapping,
                            *,
                            geometric: bool = False) -> PenGeometry
```

Realize a pen under a rotating or shearing world transform.

A uniform rotation keeps the device-aligned small pens, scaled by
``mapping.rotated_pen_scale``. Wider pens, and every pen under a
transform that does not keep circles round, are cubic ellipses on the
transformed logical radius vectors, each component's full diameter
rounded to 28.4 and halved outward. Under such a transform a CreatePen
pen is a hairline when its transformed x diameter is below 1.5 pixels;
a geometric pen never is.

<a id="pillow_wmf.stroke.frame_footprint"></a>

#### frame\_footprint

```python
def frame_footprint(width, height, scale_x, scale_y)
```

Rectangular frame support realized through GDI's geometric pen.

<a id="pillow_wmf.stroke.widen_segment"></a>

#### widen\_segment

```python
def widen_segment(segment: StrokeSegment,
                  pen: PenGeometry,
                  *,
                  cap_start=True,
                  cap_end=True,
                  miter=False) -> Polygon
```

Construct a stroke body and requested endpoint caps in 28.4 units.

<a id="pillow_wmf.stroke.join_outline"></a>

#### join\_outline

```python
def join_outline(first: StrokeSegment,
                 second: StrokeSegment,
                 pen: PenGeometry,
                 *,
                 miter=False) -> Polygon
```

Cover the exterior turn between two incident stroke bodies.

<a id="pillow_wmf.stroke.line_outline"></a>

#### line\_outline

```python
def line_outline(start: Point, end: Point, width: int, scale_x,
                 scale_y) -> Polygon
```

Device-integer convenience entry point for diagnostic path probes.

<a id="pillow_wmf.stroke.cosmetic_span"></a>

#### cosmetic\_span

```python
def cosmetic_span(start: Point, end: Point) -> range
```

Unclipped, directed major-axis pixel span, in constant time.

Only endpoint diamonds can shorten the span; interior grid intersections
each own a pixel. This counts style steps even when the whole line is off
screen, without enumerating arbitrarily distant coordinates.

<a id="pillow_wmf.stroke.cosmetic_line"></a>

#### cosmetic\_line

```python
def cosmetic_line(start: Point,
                  end: Point,
                  width: int,
                  height: int,
                  *,
                  span: range | None = None)
```

GIQ coverage for a 28.4 segment, including fractional curve vertices.

Choose the closest minor-coordinate pixel at each major grid intersection
(ties to the smaller coordinate). A pixel is emitted when the segment exits
its half-pixel diamond. Endpoint ownership uses the legacy GIQ boundary
rules (including slope +/-1 edges), not a blanket start/end convention.
Bounds restrict grid enumeration without changing the original line.

<a id="pillow_wmf.raster_paint"></a>

# pillow\_wmf.raster\_paint

Pixel painting against a surface and explicitly supplied drawing state.

<a id="pillow_wmf.raster_paint.RasterPainter"></a>

## RasterPainter Objects

```python
@dataclass
class RasterPainter()
```

Paint one operation against stable pen/mapping state; never retain across calls.

<a id="pillow_wmf.raster_paint.RasterPainter.source_blt"></a>

#### source\_blt

```python
def source_blt(bitmap,
               horizontal,
               vertical,
               operation,
               *,
               pad_bounds=None,
               transparent=None,
               mask=None,
               mode=None)
```

Apply a realized source. ``transparent`` skips source pixels of that colour.

``mask`` is ``(sample, background)``: where ``sample(sx, sy)`` is false
the ``background`` ROP3 applies instead of ``operation``.

<a id="pillow_wmf.raster_paint.RasterPainter.alpha_blt"></a>

#### alpha\_blt

```python
def alpha_blt(bitmap, alpha, horizontal, vertical, constant, blend)
```

Composite a stretched source; ``alpha`` is per-pixel or None for ``constant`` only.

``blend(source, destination, source_alpha, constant)`` combines one channel.

<a id="pillow_wmf.raster_paint.RasterPainter.span"></a>

#### span

```python
def span(y: int,
         start: int,
         end: int,
         color: tuple[int, int, int],
         *,
         operation: int | None = None) -> None
```

Paint the row run ``[start, end)`` in one colour, as ``pixel`` would each pixel.

<a id="pillow_wmf.raster_paint.RasterPainter.hairline_rectangle"></a>

#### hairline\_rectangle

```python
def hairline_rectangle(left, top, right, bottom)
```

Copy a solid one-pixel frame and optional fill inside half-open device bounds.

<a id="pillow_wmf.raster_paint.RasterPainter.fill_box"></a>

#### fill\_box

```python
def fill_box(left: int, top: int, right: int, bottom: int,
             brush: Brush | None) -> None
```

Brush a half-open device rectangle with the current ROP2.

<a id="pillow_wmf.raster_paint.RasterPainter.plg_blt"></a>

#### plg\_blt

```python
def plg_blt(source, corners, rectangle, sample=None) -> None
```

Copy a source rectangle onto a 28.4 parallelogram.

``corners`` are the destination of the source's upper-left,
upper-right and lower-left corners. Each pixel inverts the mapping
at its integer point nudged right along device x, so a source
column or row on an exact boundary is the one just to the right of
the point. ``sample`` decides per source pixel whether a mask lets
it through.

<a id="pillow_wmf.raster_paint.RasterPainter.transform_blt"></a>

#### transform\_blt

```python
def transform_blt(source,
                  corners,
                  rectangle,
                  rop,
                  *,
                  mask=None,
                  background_rop=None,
                  blend=None) -> None
```

A transfer under a rotating or shearing transform.

It covers the polygon fill of its 28.4 destination parallelogram,
and each pixel takes the source sample at the floor of its inverted
integer point, nudged right along device x to break ties; samples
clamp into the source rectangle. ``mask`` chooses ``rop`` or ``background_rop`` per
source pixel, as MaskBlt does.

<a id="pillow_wmf.raster_paint.RasterPainter.transform_pat_blt"></a>

#### transform\_pat\_blt

```python
def transform_pat_blt(corners, rop) -> None
```

PatBlt under a rotating transform: the brush fills the parallelogram.

<a id="pillow_wmf.raster_paint.RasterPainter.gradient_rectangle"></a>

#### gradient\_rectangle

```python
def gradient_rectangle(corners, *, vertical: bool) -> None
```

Shade a device rectangle between two corner colours along one axis.

Each 16-bit channel advances by a floored 16.16 step per pixel from
the leading edge, and the top 8 bits are kept.

<a id="pillow_wmf.raster_paint.RasterPainter.gradient_triangle"></a>

#### gradient\_triangle

```python
def gradient_triangle(corners) -> None
```

Shade a device triangle as native GradientFill does (see ``gradient.py``).

<a id="pillow_wmf.raster_paint.RasterPainter.pen_pixel"></a>

#### pen\_pixel

```python
def pen_pixel(x: int, y: int) -> None
```

Paint one pixel of a geometric pen footprint, through its brush if any.

<a id="pillow_wmf.raster_paint.RasterPainter.pen_shape"></a>

#### pen\_shape

```python
@cached_property
def pen_shape() -> PenShape | None
```

Outline construction for geometric caps and joins other than round.

<a id="pillow_wmf.raster_paint.RasterPainter.widen_shape"></a>

#### widen\_shape

```python
@cached_property
def widen_shape() -> PenShape
```

The pen as the native widener sees it: round caps and joins unless extended.

<a id="pillow_wmf.raster_paint.RasterPainter.widened_outlines"></a>

#### widened\_outlines

```python
def widened_outlines(paths: tuple[DevicePath, ...]) -> list[Polygon]
```

WidenPath's closed outlines, as the native widener builds them.

<a id="pillow_wmf.raster_paint.RasterPainter.contour_spans"></a>

#### contour\_spans

```python
def contour_spans(contours: tuple[Polygon, ...], *, fill_mode=ALTERNATE)
```

Yield ``(y, start, end)`` covered runs, clipped to the image.

<a id="pillow_wmf.text"></a>

# pillow\_wmf.text

Explicit font selection, encoding policy and linked glyph runs.

<a id="pillow_wmf.text.StockFont"></a>

## StockFont Objects

```python
@dataclass(frozen=True)
class StockFont(FontRequest)
```

A stock font: GDI realizes it at its height in device pixels, whatever the mapping.

<a id="pillow_wmf.text.FontCollection"></a>

## FontCollection Objects

```python
class FontCollection()
```

Supplied faces and explicit aliases; never discover faces.

Faces are outline ``FontFace`` objects or Windows raster faces,
``BitmapFontFace.from_path`` loading every face of a ``.fon`` module.

A face that lacks the requested charset gives way to the face Windows
substitutes (``NATIVE_SUBSTITUTES``, else Arial) when it is supplied, as
native GDI's mapper does; otherwise such text is refused.

A character the selected face lacks draws its glyph 0 (``.notdef``), as
native GDI does; ``missing_glyph="error"`` refuses such text instead.

Text drawn before any font is selected uses ``default_font``; without
one it uses the System stock font, as a native DC does, which needs a
face named System.

<a id="pillow_wmf.text.FontCollection.layout_font"></a>

#### layout\_font

```python
def layout_font(request,
                face,
                scale,
                *,
                characters=None,
                advanced=False,
                aspect=1)
```

Prepare a run; controlled fonts never depend on host discovery.

<a id="pillow_wmf.text.FontCollection.resolve"></a>

#### resolve

```python
def resolve(request, *, outline=False)
```

The face drawing ``request``; ``outline`` when the transform rules out a raster face.

<a id="pillow_wmf.text.FontCollection.face_name"></a>

#### face\_name

```python
def face_name(request)
```

Resolve a logical name, or a legacy name in this ANSI environment.

<a id="pillow_wmf.text.FontRun"></a>

## FontRun Objects

```python
@dataclass(frozen=True)
class FontRun()
```

Use base line metrics, selecting supplied fallback faces only for holes.

<a id="pillow_wmf.text.FontRun.bold_overflow"></a>

#### bold\_overflow

```python
@property
def bold_overflow()
```

Whether an opaque run reaches past its end by its glyphs' ink overflow: simulated bold vector text.

<a id="pillow_wmf.text.FontRun.opaque_cell"></a>

#### opaque\_cell

```python
@property
def opaque_cell()
```

A vector font's opaque cell above and below the baseline; None uses its metrics.

<a id="pillow_wmf.text.FontRun.shape"></a>

#### shape

```python
def shape(characters, max_pixels, *, raw=False)
```

Shape SBCS control runs before choosing masks and advances.

A control run containing an unshapable character falls back to raw
character output. Its formerly invisible controls then participate in
font linking too. Separators terminate runs; they are not tab stops or
multiline layout commands. Paired advances request raw glyph output,
bypassing the control-run shaper without disabling font linking.

<a id="pillow_wmf.text_transform"></a>

# pillow\_wmf.text\_transform

Text under general GM_ADVANCED transforms: transformed glyphs and native placement.

A run is realized from the font's notional outlines through one matrix that
takes notional units to device pixels: the logical em size, the glyph
orientation and the world-to-device transform together. Glyph origins are
placed in 28.4 device units as native general-transform placement does:

- without explicit advances, each glyph's advance vector is the notional
  advance through the matrix, in 32.32 fixed point; the vectors accumulate
  and each origin takes the accumulator's whole part;
- with explicit advances, the running logical sum is scaled to 28.4 along
  the baseline in single precision and rounded, then multiplied by the
  unit baseline vector and rounded again, both half away from zero.

The vertical alignment moves the origin by the ascent or descent vector, the
horizontal alignment by the whole or half total advance (halved toward zero),
and each origin then rounds to a pixel, ``(p + 8) >> 4``.

<a id="pillow_wmf.text_transform.TransformedFont"></a>

## TransformedFont Objects

```python
@dataclass
class TransformedFont()
```

A face realized through a notional-to-device matrix.

``matrix`` is (a, b, c, d): a notional point (u, v), y up, lands at
device (a u + b v, c u + d v), y down, in pixels.

<a id="pillow_wmf.text_transform.TransformedFont.advance"></a>

#### advance

```python
def advance(index: int) -> tuple[int, int]
```

The glyph's device advance vector in 28.4 units scaled by 2^32.

A scale-only transform scales the design width by its 16.16 pixels
per unit and rounds to whole pixels; others round it to whole pixels
at the transformed x axis's pixels per em and lay it along that axis.
Runs place glyphs by logical extents instead; see ``RasterContext``.

<a id="pillow_wmf.text_transform.TransformedFont.glyph_advance"></a>

#### glyph\_advance

```python
def glyph_advance(index: int) -> tuple[int, tuple[int, int]]
```

The driver's 28.4 advance length (fxD) and vector (ptqD) along the glyph's own baseline.

A scale-only realization rounds the advance to whole pixels; others
scale the notional width without rounding.

<a id="pillow_wmf.text_transform.TransformedFont.vertical"></a>

#### vertical

```python
def vertical(units: int) -> tuple[int, int]
```

A notional vertical offset as a 28.4 device vector.

A scale-only transform takes whole pixels at its 16.16 vertical scale,
from the unrounded em as the horizontal path does.

<a id="pillow_wmf.text_transform.TransformedFont.ink_extent"></a>

#### ink\_extent

```python
def ink_extent(index: int) -> tuple[int, int]
```

The glyph's 28.4 ink top and bottom along the ascender, in whole pixels.

A scale-only realization takes them from the glyph's bitmap; others
round the notional black box out along the side vector. An empty glyph
reports a top of 0 and a bottom of one pixel, as the driver does.

<a id="pillow_wmf.text_transform.TransformedFont.frame"></a>

#### frame

```python
def frame() -> "Frame"
```

The realized font's unit vectors, cell extents and alignment vectors.

<a id="pillow_wmf.text_transform.TransformedFont.offset"></a>

#### offset

```python
def offset(units: int) -> tuple[int, int]
```

A notional vertical offset (y up) as whole device pixels, as the driver places decorations.

<a id="pillow_wmf.text_transform.TransformedFont.thickness"></a>

#### thickness

```python
def thickness(units: int) -> tuple[int, int]
```

A decoration's thickness vector; a scale-only cell keeps at least one pixel.

<a id="pillow_wmf.text_transform.TransformedFont.ink"></a>

#### ink

```python
def ink(index: int) -> tuple[int, int]
```

The glyph's black-box start and end along the baseline, 28.4.

<a id="pillow_wmf.text_transform.Frame"></a>

## Frame Objects

```python
@dataclass(frozen=True)
class Frame()
```

Unit baseline and ascender vectors, the 28.4 baseline length of a
notional unit, the 28.4 cell ascent and descent, and the alignment
vectors from the baseline to the cell's top and bottom.

<a id="pillow_wmf.text_transform.TransformedRun"></a>

## TransformedRun Objects

```python
@dataclass(frozen=True)
class TransformedRun()
```

Glyph pixel origins, the 28.4 total advance and aligned origin, and
the glyphs' 28.4 baseline offsets.

<a id="pillow_wmf.text_transform.place_run"></a>

#### place\_run

```python
def place_run(font: TransformedFont,
              indices,
              origin,
              alignment,
              *,
              advances=(),
              vertical_advances=(),
              baseline=None,
              side=None,
              extra=0,
              break_extra=0,
              breaks=(),
              max_pixels)
```

Place glyphs by native general-transform placement; ``origin`` is 28.4.

``baseline`` gives the unit baseline vector and the logical-to-28.4 scale
along it; ``side`` the same across it, for paired (ETO_PDY) advances.
``extra`` and ``break_extra`` are 28.4 spacing along the baseline after
every glyph and after each glyph whose position is in ``breaks``.

<a id="pillow_wmf.text_transform.opaque_area"></a>

#### opaque\_area

```python
def opaque_area(font: TransformedFont,
                run: TransformedRun,
                indices,
                *,
                explicit=False,
                drawn=False,
                recorded_scale=None)
```

The 28.4 corners of the cell parallelogram an opaque run fills.

Along the baseline the cell spans from the origin (or, with explicit
advances, the earliest ink) to the run's length plus any ink protruding
past its advance; across it, the cell ascent and descent. A recorded
run without explicit advances passes ``recorded_scale``. A ``drawn``
cell also reaches each glyph's ink end rounded up to a whole pixel, as
the glyph bitmaps cover; a metafile's recorded bounds do not.

<a id="pillow_wmf.text_transform.decoration_areas"></a>

#### decoration\_areas

```python
def decoration_areas(font: TransformedFont, run: TransformedRun, metrics)
```

28.4 parallelograms for each (position, thickness) decoration, from the pixel origin along the run.

<a id="pillow_wmf.text_transform.baseline_vector"></a>

#### baseline\_vector

```python
def baseline_vector(matrix, world_baseline)
```

The unit device baseline and the logical-to-28.4 scale along it, in single precision.

<a id="pillow_wmf.text_transform.scan_outline"></a>

#### scan\_outline

```python
def scan_outline(contours, *, closed, dropout=True)
```

Pixels a TrueType outline of 26.6 device points covers, y down.

A pixel is covered when its centre lies inside the outline by the nonzero
rule. A centre exactly on the outline is covered when ``closed`` (the
font's own orientation) and not when the outline is mirrored. Dropout
control then fills, along every row and column centre line, each stretch
of interior that holds no pixel centre (including vertices that only
touch the line): the pixel to the left or below, or the other neighbour
when that one lies outside the glyph bitmap. ``dropout`` false skips that
step.

<a id="pillow_wmf.surface"></a>

# pillow\_wmf.surface

Device pixels, separate from the drawing state of the contexts that paint them.

<a id="pillow_wmf.surface.Surface"></a>

## Surface Objects

```python
class Surface()
```

One RGB canvas, shared by every context that draws on it.

Clipping, mapping and raster operations are drawing state and stay with
the painting context; the surface only knows its own bounds. ``image`` is
the live canvas rather than a copy.

<a id="pillow_wmf.surface.Surface.pixels"></a>

#### pixels

```python
def pixels()
```

Per-pixel access for one operation; callers keep within bounds.

<a id="pillow_wmf.surface.Surface.fill_span"></a>

#### fill\_span

```python
def fill_span(y: int, start: int, end: int, color: tuple[int, int,
                                                         int]) -> None
```

Set the half-open row run ``[start, end)`` to one colour, within bounds.

<a id="pillow_wmf.surface.Surface.snapshot"></a>

#### snapshot

```python
def snapshot() -> RGBBitmap
```

Immutable copy, for transfers that read the canvas they paint.

<a id="pillow_wmf.color_adjustment"></a>

# pillow\_wmf.color\_adjustment

COLORADJUSTMENT as native HALFTONE stretching applies it.

Each channel is mapped independently in GDI's six-digit fixed point (FD6,
10**6 is one), in the native table builder's order: the level becomes
``level / 255`` rounded half up; the channel's gamma raises it to a power;
the reference black and white levels stretch it; contrast multiplies it by
1.015 ** contrast; brightness adds 0.375 * brightness / 100;
CA_LOG_FILTER replaces it with log8(1 + 7 * value); it is clamped to 0..1;
CA_NEGATIVE inverts it. The result is rounded to the nearest 8-bit level.

Colourfulness, red-green tint and illuminants other than the default mix
the channels: the source is first mapped through the colour engine
(``color_engine.py``), and the per-channel tables then apply to the
mapped colours.

<a id="pillow_wmf.color_adjustment.raise_power"></a>

#### raise\_power

```python
def raise_power(x: int, exponent: int, *, integer: bool = False) -> int
```

GDI's FD6 RaisePower: through its six-digit logarithm, an exact
integer exponent multiplying the logarithm directly.

<a id="pillow_wmf.color_adjustment.ColorAdjustment"></a>

## ColorAdjustment Objects

```python
@dataclass(frozen=True)
class ColorAdjustment()
```

<a id="pillow_wmf.color_adjustment.ColorAdjustment.engine"></a>

#### engine

```python
@property
def engine() -> bool
```

Whether colours are mapped through the colour engine before the tables apply.

<a id="pillow_wmf.color_adjustment.AdjustedBitmap"></a>

## AdjustedBitmap Objects

```python
class AdjustedBitmap()
```

A view of a halftone result with each pixel colour-adjusted.

<a id="pillow_wmf.text_layout"></a>

# pillow\_wmf.text\_layout

GDI text placement, spacing, background cells and decorations.

<a id="pillow_wmf.text_layout.layout_text"></a>

#### layout\_text

```python
def layout_text(font,
                text,
                x,
                y,
                alignment,
                advances,
                *,
                opaque,
                max_pixels,
                scale=1,
                extra=0,
                justification=(0, 0),
                characters=None,
                escapement=0,
                glyph_indices=None,
                vertical_advances=(),
                vertical_scale=1,
                mirrored_layout=False,
                extra_pixel_after=False,
                precise_origin=None,
                byte_lengths=(),
                byte_indexed_advances=True,
                device_run=False,
                measured=False)
```

Place independently realized glyphs; explicit advances replace metrics.

<a id="pillow_wmf.text_layout.paired_background"></a>

#### paired\_background

```python
def paired_background(glyphs, offsets, vertical_offsets, origin_x, baseline,
                      cell, x, y, escapement)
```

Bound positioned glyph cells in font space, then realize their corners.

<a id="pillow_wmf.world"></a>

# pillow\_wmf.world

World transform arithmetic as GDI performs it, in binary32.

<a id="pillow_wmf.world.fits_long"></a>

#### fits\_long

```python
def fits_long(value: float) -> bool
```

Whether GDI's float-to-long conversion accepts ``value``: magnitude below 2**32.

<a id="pillow_wmf.world.multiply"></a>

#### multiply

```python
def multiply(first: Transform,
             second: Transform,
             *,
             checked: bool = True) -> Transform | None
```

``first`` then ``second`` as native GDI multiplies them, in binary32.

Without off-diagonal terms on either side the diagonal is a single
product. Each offset is the second's off-diagonal term on the first's
other offset, plus the second's offset, plus the diagonal product, in
that order; a first with no offset passes the second's through. A
checked product fails (None) when an offset reaches 2**32.

<a id="pillow_wmf.world.in_range"></a>

#### in\_range

```python
def in_range(transform: Transform) -> bool
```

GDI's acceptance of a world transform: invertible, judged in binary32.

<a id="pillow_wmf.world.modified"></a>

#### modified

```python
def modified(current: Transform, mode: int,
             matrix: Transform) -> Transform | None
```

ModifyWorldTransform on a DC holding ``current``; None when it fails.

<a id="pillow_wmf.limits"></a>

# pillow\_wmf.limits

Default allocation/work policy, separate from WMF field sizes and GDI arithmetic.

Codec and playback Limits bound input structures and backend bookkeeping.
Raster-specific allowances bound decoded pixels and expanded geometry.

<a id="pillow_wmf.limits.Limits"></a>

## Limits Objects

```python
@dataclass(frozen=True)
class Limits()
```

Allocation/work limits; these are policy, not WMF format limits.

<a id="pillow_wmf.recording"></a>

# pillow\_wmf.recording

Draw and record the same GDI commands through exclusively owned contexts.

<a id="pillow_wmf.recording.RecordingContext"></a>

## RecordingContext Objects

```python
class RecordingContext(ExecutionContext[tuple[int, int]])
```

Pair fresh staged backends, rejecting work before either side applies it.

Issue all drawing through this wrapper after construction. Direct changes
to the image, backend state or recorder records are not captured. Rendering
a recording requires the same canvas, initial background and font setup.
Unexpected execution failures invalidate the pair; no pixel rollback is
attempted. Failed native creations are rejected rather than recorded with
potentially different object-slot lifetimes.

<a id="pillow_wmf.recording.RecordingContext.image"></a>

#### image

```python
@property
def image()
```

The live image; mutating it directly bypasses recording.

<a id="pillow_wmf.plugin"></a>

# pillow\_wmf.plugin

Pillow's entry point for the metafile formats rendered here: WMF and EMF.

Input no loader accepts remains with Pillow's existing handler.

<a id="pillow_wmf.plugin.WmfImageFile"></a>

## WmfImageFile Objects

```python
class WmfImageFile(ImageFile.ImageFile)
```

<a id="pillow_wmf.plugin.WmfImageFile.load"></a>

#### load

```python
def load(*, size=None, dpi=None, fonts=None)
```

Rasterize once; choose size or placement DPI before the first load.

Files without a declared placement have no physical size and use a
128-square canvas. Records can override the initial mapping.
Opening validates only the headers; records are read and parsed here,
so malformed records, like unsupported drawing, raise OSError rather
than returning partial art. Invalid caller options raise ValueError.

<a id="pillow_wmf.flood"></a>

# pillow\_wmf.flood

Four-connected scanline discovery, independent of brush realization.

<a id="pillow_wmf.flood.flood_spans"></a>

#### flood\_spans

```python
def flood_spans(width, height, seed, eligible)
```

Return disjoint (y, left, right) spans; right is exclusive.

Mark whole runs when discovered, then search their vertical neighbours.
No recursion and no dependence on whether painting changes a pixel.
``eligible`` must describe the unchanged source surface and clip.

<a id="pillow_wmf.constants"></a>

# pillow\_wmf.constants

GDI values used by the emulator, independent of WMF record opcodes.

<a id="pillow_wmf.halftone"></a>

# pillow\_wmf.halftone

Native RGB HALFTONE: 13-bit area weights, sharpening and tent expansion.

Includes the native colour census and fast replication-run enlargement filter.

<a id="pillow_wmf.halftone.replication_candidate"></a>

#### replication\_candidate

```python
def replication_candidate(sw, sh, width, height)
```

ComputeAABBP's integer eligibility test, before image classification.

The +500 is literal: it is not half of the source dimension. A decrease
in total pixel area overrides the small-image replication decision.

<a id="pillow_wmf.halftone.fixup_candidate"></a>

#### fixup\_candidate

```python
def fixup_candidate(sw, sh, width, height)
```

Eligibility for the colour census and its buffered source reader.

<a id="pillow_wmf.halftone.classify_content"></a>

#### classify\_content

```python
def classify_content(bitmap, x, y, width, height, *, depth=24)
```

CheckBMPNeedFixup's bounded colour census of the source rectangle.

Small images bypass the census. Medium images discount rows introducing
no new colours; large images sample every sixth row with a 20-colour cap.
The native key coarsens channels when red equals blue (not just greys).

<a id="pillow_wmf.halftone.halftone_bitmap"></a>

#### halftone\_bitmap

```python
def halftone_bitmap(bitmap, x, y, sw, sh, width, height, *, content=None)
```

Return a filtered view, no-op, or explicit request for scan replication.

A view with valid=False means no output, never replication.

<a id="pillow_wmf.halftone.ExpansionAxis"></a>

## ExpansionAxis Objects

```python
class ExpansionAxis()
```

Integrate a power-adjusted discrete tent over source pixel cells.

<a id="pillow_wmf.halftone.RunExpansionAxis"></a>

## RunExpansionAxis Objects

```python
class RunExpansionAxis()
```

Native FastExpAA's five replication-run stencils, in units of 1/32.

<a id="pillow_wmf.halftone.HalftoneExpansion"></a>

## HalftoneExpansion Objects

```python
class HalftoneExpansion()
```

Source Laplacian, then horizontal and vertical fixed-point expansion.

<a id="pillow_wmf.halftone.HalftoneExpansion.row_pixels"></a>

#### row\_pixels

```python
def row_pixels(columns: range, y: int)
```

Yield a visible span in source order or mirrored order, with in-bounds coordinates.

<a id="pillow_wmf.halftone.area_weights"></a>

#### area\_weights

```python
def area_weights(source_length, destination_length, index)
```

Integrate source cells using quantized *cumulative* boundaries.

Taking differences after quantization carries the division remainder across
contributions. Rounding independently computed overlap weights does not.
Coordinates use the common integer grid: source cells are D units wide,
destination cells S units wide. Each output's weights sum to exactly 8192.

<a id="pillow_wmf.halftone.HalftoneReduction"></a>

## HalftoneReduction Objects

```python
class HalftoneReduction()
```

Lazy bitmap view; destination clipping does not change filtering phase.

Bounded per-transfer caches avoid allocating the destination or a potentially
large source-height intermediate image. Output pixels remain ordinary RGB
samples consumed by the shared transfer compositor.

<a id="pillow_wmf.halftone.HalftoneReduction.virtual_rows"></a>

#### virtual\_rows

```python
@property
def virtual_rows()
```

Whether an unreduced view passes rows outside the source through to it.

<a id="pillow_wmf.halftone.HalftoneReduction.scan"></a>

#### scan

```python
def scan(x, y)
```

An unreduced source sample, including the source's virtual rows.

<a id="pillow_wmf.text_encoding"></a>

# pillow\_wmf.text\_encoding

Windows text code pages and source-byte spans.

<a id="pillow_wmf.text_encoding.decode_single_byte"></a>

#### decode\_single\_byte

```python
def decode_single_byte(data, codepage)
```

Decode using Windows NLS mappings, including undefined/vendor bytes.

<a id="pillow_wmf.text_encoding.decode_utf8"></a>

#### decode\_utf8

```python
def decode_utf8(data)
```

CP_UTF8 text: each malformed sequence becomes U+FFFD; advances index characters.

<a id="pillow_wmf.text_encoding.decode_codepage"></a>

#### decode\_codepage

```python
def decode_codepage(data, codepage)
```

Decode characters and their source spans through one code-page policy.

<a id="pillow_wmf.playback"></a>

# pillow\_wmf.playback

Playback bookkeeping shared by metafile players, independent of record formats.

<a id="pillow_wmf.playback.PlaybackError"></a>

## PlaybackError Objects

```python
class PlaybackError(ValueError)
```

A stream's handle references or backend results are invalid.

<a id="pillow_wmf.playback.Omission"></a>

## Omission Objects

```python
@dataclass(frozen=True)
class Omission()
```

A record the backend did not draw; ``function`` is its format's record type.

<a id="pillow_wmf.playback.Omissions"></a>

## Omissions Objects

```python
class Omissions()
```

Collect unsupported records, or raise on the first one when strict.

<a id="pillow_wmf.playback.SaveLevels"></a>

## SaveLevels Objects

```python
class SaveLevels()
```

A file's save levels beside the backend's own identifiers.

File levels count every save record, including those the backend omitted.
Backend levels do not, and can also retain frames left by a restore the
backend rejected. Restores are addressed by file level and translated.

<a id="pillow_wmf.playback.SaveLevels.save"></a>

#### save

```python
def save() -> None
```

Open a file level; it stays unsupported until ``saved`` records a result.

<a id="pillow_wmf.playback.SaveLevels.saved"></a>

#### saved

```python
def saved(identifier) -> bool
```

Record the backend's identifier for the newest level, if it is valid.

<a id="pillow_wmf.playback.SaveLevels.restore"></a>

#### restore

```python
def restore(level: int)
```

Pop file levels down to ``level``: absolute if positive, else relative.

Returns ``MISSING`` for a level the file never reached, leaving the
levels untouched; otherwise the backend identifier, or ``None`` when
that save was unsupported.

<a id="pillow_wmf.playback.SaveLevels.backend_level"></a>

#### backend\_level

```python
def backend_level(identifier: int, level: int) -> int
```

The backend's reference for a restore the file addressed as ``level``.

<a id="pillow_wmf.playback.SaveLevels.restored"></a>

#### restored

```python
def restored(identifier: int) -> None
```

Drop the backend levels a successful restore released.

<a id="pillow_wmf._values"></a>

# pillow\_wmf.\_values

Snapshot sequence inputs so recorded commands cannot change underneath us.

<a id="pillow_wmf.transfer"></a>

# pillow\_wmf.transfer

Prepare source transfers without changing pixels or drawing state.

<a id="pillow_wmf.transfer.TransferPreparation"></a>

## TransferPreparation Objects

```python
@dataclass(frozen=True)
class TransferPreparation()
```

Inputs from the current DC, valid during one preparation operation.

The surface is read only here; self-blits snapshot it before execution.
Mapping, palette and clipping retain their current native semantics.

<a id="pillow_wmf.transfer.TransferPreparation.prepare_device"></a>

#### prepare\_device

```python
def prepare_device(args) -> SourceTransfer | TransferAction
```

Realize a scan band without stretching its device-pixel geometry.

<a id="pillow_wmf.raster_state"></a>

# pillow\_wmf.raster\_state

Selected drawing objects and the state retained by SaveDC.

<a id="pillow_wmf.raster_state.TextState"></a>

## TextState Objects

```python
@dataclass(frozen=True)
class TextState()
```

Logical font, alignment and spacing retained by SaveDC/RestoreDC.

<a id="pillow_wmf.raster_state.TextState.font"></a>

#### font

None uses the caller's configured default, if any.

<a id="pillow_wmf.raster_state.DrawingState"></a>

## DrawingState Objects

```python
@dataclass
class DrawingState()
```

Live DC state, also used for snapshots of its selected objects.

Snapshotting copies the mutable mapping. Immutable pens, brushes, clips
and text settings retain their identity. Palettes deliberately remain
shared: their entries belong to the object, not to the saved DC.
Images, font caches and handle allocation are owned by the context.

<a id="pillow_wmf.raster_state.DrawingState.arc_direction"></a>

#### arc\_direction

AD_COUNTERCLOCKWISE

<a id="pillow_wmf.text_math"></a>

# pillow\_wmf.text\_math

Shared fixed-point font rotation for glyph realization and placement.

<a id="pillow_wmf.text_math.text_rotation"></a>

#### text\_rotation

```python
def text_rotation(escapement)
```

Share the font scaler's 16.16 rotation with baseline placement.

<a id="pillow_wmf.system_fonts"></a>

# pillow\_wmf.system\_fonts

Opt-in host font discovery, separate from controlled-font rendering.

<a id="pillow_wmf.system_fonts.font_paths"></a>

#### font\_paths

```python
def font_paths()
```

Use Fontconfig's configured inventory, or conventional system directories.

<a id="pillow_wmf.system_fonts.Coverage"></a>

## Coverage Objects

```python
class Coverage()
```

Immutable set of codepoints, stored as sorted half-open ranges.

Host inventories can hold millions of mapped codepoints; contiguous
blocks keep the shared catalogue small. Membership is a bisection.

<a id="pillow_wmf.system_fonts.SystemFontCollection"></a>

## SystemFontCollection Objects

```python
class SystemFontCollection(FontCollection)
```

Best-effort installed fonts; construct one collection per rendering job.

Discovery is lazy. Pass paths to use a bounded application font inventory
instead of the host. Outline faces and Windows raster and vector modules
(``.fon``, ``.fnt``) are catalogued; unsupported formats are ignored. A raster face
is chosen only by its own name and substitutes for no other family; under
outline-only precisions or transforms it gives way to an outline face, as
in Windows' mapper; a vector face refuses them. Text before any font is selected uses System when a
raster System face is installed, else Arial. Missing glyphs use .notdef
after installed Unicode fallbacks have been exhausted.
Immutable catalogues are shared across jobs, including host discovery.
Call clear_cache() after installing, removing or replacing fonts, then
construct a new collection. Existing jobs retain their inventory snapshot.

<a id="pillow_wmf.system_fonts.SystemFontCollection.default_font"></a>

#### default\_font

```python
@property
def default_font()
```

The configured default; else the System stock font when a System face is installed, else Arial.

<a id="pillow_wmf.system_fonts.SystemFontCollection.clear_cache"></a>

#### clear\_cache

```python
@staticmethod
def clear_cache()
```

Refresh discovery/catalogues for future jobs; live jobs stay unchanged.

Loaded FreeType faces and substitution reports are never shared.
Changes to files at existing paths also require this explicit refresh.

<a id="pillow_wmf.paint"></a>

# pillow\_wmf.paint

Boolean raster operations for RGB pattern, source and destination pixels.

<a id="pillow_wmf.paint.rop3"></a>

#### rop3

```python
def rop3(rop: int, pattern: RGB, source: RGB, destination: RGB) -> RGB
```

Evaluate the eight-entry P,S,D table in bits 16..23 of a GDI ROP.

Split on P: each half is an S,D binary table. This covers all 256
functions without a catalogue of named raster-operation exceptions.

<a id="pillow_wmf.paint.pattern_rop2"></a>

#### pattern\_rop2

```python
def pattern_rop2(rop: int) -> int | None
```

Reduce a source-independent ROP3 to ROP2; otherwise return None.

<a id="pillow_wmf.paint.rop2"></a>

#### rop2

```python
def rop2(mode: int, source: RGB, destination: RGB) -> RGB
```

Apply the four-entry P,D truth table encoded by a WMF ROP2 value.

The entries are ordered (P,D) = 00, 01, 10, 11. Windows numbers the
sixteen possible tables from 1 through 16, so the table bits are mode-1.

<a id="pillow_wmf.dbcs"></a>

# pillow\_wmf.dbcs

Decoded text retains byte spans for ANSI GDI's byte-indexed advances.

<a id="pillow_wmf.dbcs.collapse_advances"></a>

#### collapse\_advances

```python
def collapse_advances(advances, byte_lengths, *, byte_indexed=True)
```

Map ANSI advances to characters, including signed x or y offsets.

GDI collapses byte entries only for CP932/936/949/950. Johab and Mac pages
keep the first character-count entries; trailing byte entries are unused.
The WMF array must still supply an entry for every source byte.

<a id="pillow_wmf.dbcs.decode_cp932"></a>

#### decode\_cp932

```python
def decode_cp932(data)
```

Decode Windows Japanese text with source-byte spans.

<a id="pillow_wmf.dbcs.decode_dbcs"></a>

#### decode\_dbcs

```python
def decode_dbcs(data, codepage)
```

Decode Windows DBCS text, preserving NLS replacement boundaries.

A malformed pair consumes both bytes and becomes the page's replacement
character: KATAKANA MIDDLE DOT for Japanese pages, question mark for others.
NUL is the exception: it is retained as a separate character. A dangling
lead byte also becomes the replacement. Python codecs provide the base
mappings; explicit Windows extensions preserve vendor and Jamo mappings.

<a id="pillow_wmf.numeric"></a>

# pillow\_wmf.numeric

Storage precision shared by GDI arithmetic, not a universal rounding rule.

<a id="pillow_wmf.numeric.float32"></a>

#### float32

```python
def float32(value: float) -> float
```

Round one arithmetic result to IEEE-754 binary32.

<a id="pillow_wmf.numeric.efloat_sqrt"></a>

#### efloat\_sqrt

```python
def efloat_sqrt(value: float) -> float
```

GDI's single-precision square root: the mantissa's root truncated to 24 bits.

<a id="pillow_wmf.vector_font"></a>

# pillow\_wmf.vector\_font

Windows vector (stroke) fonts: scaling, stroke placement and simulated styles.

A vector FNT glyph is a list of strokes on the font's design grid, with y
down from the top of the cell and the baseline at the font's ascent. GDI
realizes a vector face as follows:

* **Scale.** A positive height ``h`` scales the design cell (its pixel
  height) to ``h`` device pixels; a negative height scales the character
  height (cell less internal leading) to ``-h``; zero is a 16 pixel
  character height. Under GM_COMPATIBLE the horizontal scale is the vertical
  one times the font's vertical over horizontal resolution, so a font
  digitized for non-square pixels keeps its aspect on a square device. Each
  axis maps the requested height by its own scale, so an anisotropic page
  stretches the glyphs. A requested width scales the font's average width
  to it instead.
* **Metrics.** The cell is ``h`` pixels high and the ascent is the design
  ascent scaled and rounded half up; the descent is the rest.
* **Advances.** Each glyph advances by its scaled width truncated to 28.4
  and rounded half up to whole pixels. GDI derives that horizontal scale
  from the vertical one in single precision, so an exact half on the design
  grid can round down.
* **Strokes.** Each point is placed in 28.4 device units from the glyph's
  cell origin on the baseline: the scaled design offset truncated toward
  zero. A point is held within the glyph's cell: no further right than the
  start of its last pixel column, and no lower than one pixel above the
  scaled bottom of the design cell. Strokes are cosmetic lines in the text
  colour; the pen, brush and mix mode do not apply.
* **Bold.** A weight more than 150 above the face's draws every stroke again
  one pixel to the right, which may reach one pixel further right in the
  cell. Advances are unchanged.
* **Italic.** Each point moves right by half its distance in design units
  above the bottom of the cell, rounded down to a whole unit, before
  scaling; such points are not held within the cell horizontally. Advances
  are unchanged.
* **Background.** An opaque run covers the scaled design cell, widened to
  whole pixels above and below the baseline, across the run's advances. It
  reaches further right for italic by half the cell height in design
  units, scaled, truncated, plus one pixel; bold adds two more pixels to
  that. Upright bold reaches one pixel further, or as far as any glyph's
  ink passes its own advance if that is more.
* **Decorations.** Underline and strikeout are rules one pixel thick, two
  for bold, across the run's advances. The underline starts two design units
  below the baseline and the strikeout a third of the character height
  above it, each scaled and rounded half up.

Control characters are drawn with a system fallback face and are refused,
as are rotation (escapement or orientation), GM_ADVANCED and simulated bold
above 80 pixels, where GDI's offset between the strikes grows. Where a
scaled horizontal offset falls exactly on a 28.4 boundary GDI sometimes
places it 1/16 pixel left; that precision is not modelled.

<a id="pillow_wmf.vector_font.VectorFontFace"></a>

## VectorFontFace Objects

```python
class VectorFontFace(BitmapFontFace)
```

One vector font; a ``FontCollection`` face like ``BitmapFontFace``.

<a id="pillow_wmf.vector_font.VectorFontFace.realize"></a>

#### realize

```python
def realize(request,
            scale,
            *,
            missing_glyph="notdef",
            advanced=False,
            aspect=1,
            codepage=None)
```

Realize for a device scale; ``codepage`` decodes the font's bytes (its charset's).

<a id="pillow_wmf.vector_font.VectorStrike"></a>

## VectorStrike Objects

```python
@dataclass
class VectorStrike()
```

A realized vector font, placed like ``BitmapRaster``.

Glyph masks are its strokes rasterized relative to the cell origin on
the baseline: cosmetic lines are unchanged by whole-pixel translation.

<a id="pillow_wmf.vector_font.VectorStrike.italic_overhang"></a>

#### italic\_overhang

```python
@property
def italic_overhang()
```

TEXTMETRIC's italic overhang: half the cell height less one.

<a id="pillow_wmf.vector_font.VectorStrike.overhang"></a>

#### overhang

```python
@property
def overhang()
```

TEXTMETRIC's overhang: the italic overhang, plus one pixel for bold.

<a id="pillow_wmf.vector_font.VectorStrike.background_overhang"></a>

#### background\_overhang

```python
@property
def background_overhang()
```

How far an opaque run reaches past its advance cells, and past its end.

<a id="pillow_wmf.vector_font.VectorStrike.bold_overflow"></a>

#### bold\_overflow

```python
@property
def bold_overflow()
```

Whether an opaque run reaches past its end by its glyphs' ink overflow.

<a id="pillow_wmf.vector_font.VectorStrike.glyph_index"></a>

#### glyph\_index

```python
def glyph_index(index, max_pixels)
```

A vector glyph index is a byte code; one outside the font draws its default character.

<a id="pillow_wmf.vector_font.VectorStrike.advance"></a>

#### advance

```python
def advance(width)
```

A design width in whole device pixels.

<a id="pillow_wmf.vector_font.VectorStrike.strokes"></a>

#### strokes

```python
def strokes(source)
```

The glyph's strokes in 28.4 device units from its cell origin on the baseline.

<a id="pillow_wmf.geometry"></a>

# pillow\_wmf.geometry

Device paths in 28.4 fixed point, retained through scan conversion.

<a id="pillow_wmf.geometry.GeometryBudget"></a>

## GeometryBudget Objects

```python
@dataclass
class GeometryBudget()
```

Cumulative generated geometry allowance owned by one raster context.

<a id="pillow_wmf.geometry.charge_geometry_points"></a>

#### charge\_geometry\_points

```python
def charge_geometry_points(count=1)
```

Charge before generating vertices, including copies used by strokes.

Scoped context state lets low-level curve and pen helpers share the same
allowance without attaching mutable render state to immutable paths.
Standalone helpers retain their per-curve limit.

<a id="pillow_wmf.geometry.DevicePath"></a>

## DevicePath Objects

```python
@dataclass(frozen=True)
class DevicePath()
```

Connected line/cubic commands, retained until the stroke is realized.

<a id="pillow_wmf.geometry.DevicePath.rectangle"></a>

#### rectangle

```python
@classmethod
def rectangle(cls, left: int, top: int, right: int, bottom: int)
```

A closed rectangle in fixed device coordinates, starting top-right.

<a id="pillow_wmf.geometry._CurveAxis"></a>

## \_CurveAxis Objects

```python
@dataclass
class _CurveAxis()
```

One axis of an adaptive forward-difference cubic.

Curvature terms describe the end and start of the current interval.
Keeping them alongside position and advance lets us walk the curve or
change interval size without repeatedly evaluating its polynomial.

<a id="pillow_wmf.geometry._CurveAxis.controls"></a>

#### controls

```python
def controls() -> tuple[int, int, int, int]
```

Recover rounded controls for one coarse interval of a large curve.

<a id="pillow_wmf.geometry.flatten_cubic"></a>

#### flatten\_cubic

```python
def flatten_cubic(control: Cubic) -> Polygon
```

Flatten using GDI's integer adaptive curve walk; see gdi-curves.md.

Arithmetic shifts during step changes are observable. Exact recursive
subdivision can choose identical sample parameters but different vertices.
Each curve is limited to MAX_CURVE_POINTS generated vertices, including
off-screen geometry; exceeding this allocation policy aborts rendering.

<a id="pillow_wmf.geometry.contains"></a>

#### contains

```python
def contains(polygons: tuple[Polygon, ...],
             x: int,
             y: int,
             *,
             fill_mode: int = 1) -> bool
```

Evaluate alternate or winding coverage at a device-pixel coordinate.

<a id="pillow_wmf.geometry.coverage_spans"></a>

#### coverage\_spans

```python
def coverage_spans(polygons: tuple[Polygon, ...],
                   left: int,
                   top: int,
                   right: int,
                   bottom: int,
                   *,
                   fill_mode: int = 1)
```

Yield ``(y, start, end)`` runs where ``contains`` holds within bounds.

This is exactly ``contains`` evaluated at every pixel, computed per row.
An edge crossing sample row ``py`` satisfies ``cross * direction < 0``
precisely for ``16 * x * |dy| < t``, so it contributes its direction to
every pixel left of the integer cutoff ``ceil(t / (16 * |dy|))``.
Runs are ordered by row, then column, and adjacent runs are merged.

<a id="pillow_wmf.emf.records"></a>

# pillow\_wmf.emf.records

EMF record envelopes and the explicit typed-record registry.

Every record is a 32-bit type, a 32-bit byte size that includes the envelope,
and a payload padded to a DWORD boundary. Unknown types stay opaque. A typed
record keeps any bytes after its decoded fields as ``trailing``, and a record
whose decoded fields cannot reproduce its input exactly is kept opaque, so
preserving serialization is byte-exact for every accepted file.

<a id="pillow_wmf.emf.records.OffsetRecord"></a>

## OffsetRecord Objects

```python
class OffsetRecord(FixedRecord)
```

Fixed fields, then data that those fields address by record offset.

``data`` holds every byte after the fixed fields, so arbitrary producer
layouts round-trip. Offsets are checked only when a blob is requested.

<a id="pillow_wmf.emf.records.OffsetRecord.data_offset"></a>

#### data\_offset

```python
def data_offset() -> int
```

Record offset of the first ``data`` byte.

<a id="pillow_wmf.emf.records.OffsetRecord.record_bytes"></a>

#### record\_bytes

```python
def record_bytes(offset: int, size: int) -> bytes
```

Bytes addressed from the record start, envelope and fields included, as playback reads them.

<a id="pillow_wmf.emf.records.define"></a>

#### define

```python
def define(module: str,
           name: str,
           kind: RecordType,
           layout: str,
           names: tuple[str, ...],
           base=FixedRecord)
```

Declare and register a record class from a struct layout and field names.

<a id="pillow_wmf.emf.objects"></a>

# pillow\_wmf.emf.objects

Wire-level EMF object structures.

<a id="pillow_wmf.emf.objects.LogFont"></a>

## LogFont Objects

```python
@dataclass(frozen=True)
class LogFont()
```

LogFont, MS-EMF 2.2.13; the face name is 32 UTF-16LE code units.

<a id="pillow_wmf.emf.objects.LogFont.face"></a>

#### face

```python
@property
def face() -> str
```

The face name up to its first NUL; undecodable units are replaced.

<a id="pillow_wmf.emf.objects.read_palette_entries"></a>

#### read\_palette\_entries

```python
def read_palette_entries(reader: Reader,
                         count: int) -> tuple[tuple[int, int, int, int], ...]
```

Read PaletteEntry objects (red, green, blue, flags), MS-EMF 2.2.18.

<a id="pillow_wmf.emf.objects.region_rectangles"></a>

#### region\_rectangles

```python
def region_rectangles(data: bytes) -> tuple[tuple[int, int, int, int], ...]
```

Rectangles of a RegionData object, MS-EMF 2.2.24, in device units.

<a id="pillow_wmf.emf.text"></a>

# pillow\_wmf.emf.text

Text records: ExtTextOutA/W, PolyTextOutA/W (MS-EMF 2.3.5, EmrText 2.2.5) and SmallTextOut.

<a id="pillow_wmf.emf.text.ExtTextOutRecord"></a>

## ExtTextOutRecord Objects

```python
@dataclass(frozen=True)
class ExtTextOutRecord(OffsetRecord)
```

Text and advances addressed by offset.

Playback always reads the fixed layout with the rectangle present, whatever
ETO_NO_RECT says (MS-EMF describes the rectangle as optional). ``rectangle``
and ``dx_offset`` are None only for a record too short to hold them, which
native playback rejects.

<a id="pillow_wmf.emf.text.ExtTextOutRecord.text"></a>

#### text

```python
@property
def text() -> bytes
```

The undecoded string: bytes for ExtTextOutA, UTF-16LE for ExtTextOutW.

<a id="pillow_wmf.emf.text.ExtTextOutRecord.advances"></a>

#### advances

```python
@property
def advances() -> tuple[int, ...]
```

Per-character advances, interleaved x/y pairs when ETO_PDY is set.

<a id="pillow_wmf.emf.text.ExtTextOutRecord.playable"></a>

#### playable

```python
def playable() -> bool
```

Whether native playback accepts the record's size and offsets.

<a id="pillow_wmf.emf.text.EmrText"></a>

## EmrText Objects

```python
@dataclass(frozen=True)
class EmrText()
```

One string of a PolyTextOut record; offsets address the record's data.

Like ExtTextOut, each entry always carries its rectangle.

<a id="pillow_wmf.emf.text.PolyTextOutRecord"></a>

## PolyTextOutRecord Objects

```python
@dataclass(frozen=True)
class PolyTextOutRecord(OffsetRecord)
```

<a id="pillow_wmf.emf.text.PolyTextOutRecord.advances"></a>

#### advances

```python
def advances(index: int) -> tuple[int, ...]
```

Playback always reads advances; a zero offset addresses the record header.

<a id="pillow_wmf.emf.text.PolyTextOutRecord.playable"></a>

#### playable

```python
def playable() -> bool
```

Whether native playback accepts every entry's string and advance extents.

<a id="pillow_wmf.emf.text.SmallTextOut"></a>

## SmallTextOut Objects

```python
@register

@dataclass(frozen=True)
class SmallTextOut(Record)
```

Text without advances: 8-bit with SMALLTEXT_TYPE_ANSI, else UTF-16LE.

``bounds`` is None exactly when ETO_NO_RECT is set.

<a id="pillow_wmf.emf.constants"></a>

# pillow\_wmf.emf.constants

EMF record type values, MS-EMF 2.1.1, and comment identifiers, 2.3.3.

<a id="pillow_wmf.emf.constants.SIGNATURE"></a>

#### SIGNATURE

" EMF", MS-EMF 2.1.14 FormatSignature.ENHMETA_SIGNATURE

<a id="pillow_wmf.emf.constants.CommentIdentifier"></a>

## CommentIdentifier Objects

```python
class CommentIdentifier(IntEnum)
```

First DWORD of an EMR_COMMENT payload, MS-EMF 2.3.3.

<a id="pillow_wmf.emf.constants.CommentIdentifier.EMFPLUS"></a>

#### EMFPLUS

"EMF+"

<a id="pillow_wmf.emf.constants.CommentIdentifier.PUBLIC"></a>

#### PUBLIC

"GDIC"

<a id="pillow_wmf.emf.transform"></a>

# pillow\_wmf.emf.transform

The world transform native EMF playback gives the target DC.

PlayEnhMetaFile leaves the DC in MM_TEXT and GM_ADVANCED. It keeps the
metafile's own page state (mapping mode, window and viewport), layout and
world transform itself, and after each change sets the DC's world transform to

    world, then page, then right-to-left mirror, then frame fit

as one float32 matrix. The frame fit maps the header's picture frame, in
0.01 mm, onto the target rectangle. Physical mapping modes take their
extents from the header's millimetre size, not from a display's DPI.

<a id="pillow_wmf.emf.transform.divide"></a>

#### divide

```python
def divide(numerator, denominator) -> float
```

A binary32 division of two binary32 values, correctly rounded.

<a id="pillow_wmf.emf.transform.frame_fit"></a>

#### frame\_fit

```python
def frame_fit(header: Header,
              rect: tuple[int, int, int, int],
              parent: Transform = IDENTITY_TRANSFORM) -> Transform
```

Map reference-device logical units onto ``rect`` through the picture frame.

A logical unit is one header device pixel, ``millimetres * 100 / pixels``
frame units across. The frame width is ``right - left``; an empty axis
counts as one frame unit over a target one pixel wider. A reversed frame
makes native playback fail. The fit is composed with the target DC's
transform (``parent``) and then, when neither has off-diagonal terms and
both scales lie within [0.999, 1.001] in binary32, the scales become
exactly 1.

<a id="pillow_wmf.emf.transform.natural_size"></a>

#### natural\_size

```python
def natural_size(header: Header) -> tuple[int, int]
```

The picture frame in header device pixels, at least one pixel.

<a id="pillow_wmf.emf.transform.MetafilePage"></a>

## MetafilePage Objects

```python
class MetafilePage(Mapping)
```

The metafile's own page state as playback emulates it.

An isotropic adjustment that would collapse an axis rejects the record,
leaving the extents unchanged, where a DC keeps one unit instead.

<a id="pillow_wmf.emf.transform.PlaybackTransform"></a>

## PlaybackTransform Objects

```python
class PlaybackTransform()
```

Track mapping records and the target DC's world transform (``device``).

Native playback keeps the metafile's page state and world transform in a
hidden DC. After a record changes them it reads that DC's world-to-device
transform, multiplies it by the frame fit and sets the product on the
target; a product whose offset overflows, or that is not invertible,
leaves the target unchanged. A left-multiplying ModifyWorldTransform is
instead applied to the target's own transform directly.

<a id="pillow_wmf.emf.transform.PlaybackTransform.matrix"></a>

#### matrix

```python
def matrix() -> Transform | None
```

The hidden DC's world-to-device transform times the fit; None when that overflows.

<a id="pillow_wmf.emf.transform.PlaybackTransform.restore"></a>

#### restore

```python
def restore(level: int) -> None
```

Restore a relative level the file reached; others leave the state unchanged.

<a id="pillow_wmf.emf.player"></a>

# pillow\_wmf.emf.player

Translate EMF records to backend calls without rasterizing or decoding text.

Playback follows PlayEnhMetaFile: the backend is put in GM_ADVANCED, and the
metafile's mapping records become one world transform that also fits the
picture frame to the target rectangle (see ``transform``). Other records
translate only where their meaning matches an existing GDI call; the rest
are reported as omissions, so a caller can tell a complete rendering from a
partial one. Comments never draw; EMF+ drawing is reported only when a file
has no GDI fallback for it.

<a id="pillow_wmf.emf.player.Unsupported"></a>

## Unsupported Objects

```python
class Unsupported(Exception)
```

A record with no equivalent GDI call yet; becomes an omission.

<a id="pillow_wmf.emf.player.Stop"></a>

## Stop Objects

```python
class Stop(Exception)
```

Native playback rejects the record and plays nothing after it.

<a id="pillow_wmf.emf.player.Fails"></a>

## Fails Objects

```python
class Fails(Exception)
```

Native playback fails the record without drawing; an object it creates is not made.

<a id="pillow_wmf.emf.player.culling_box"></a>

#### culling\_box

```python
def culling_box(box, header)
```

The clip box widened by the margin native playback allows for rounding.

Each axis widens by one logical unit, or by one more than the whole
number of reference-display pixels per metafile device pixel when the
metafile's device is denser.

<a id="pillow_wmf.emf.player.culled"></a>

#### culled

```python
def culled(record, box) -> bool
```

Whether a record's non-empty bounds lie wholly outside the culling box.

<a id="pillow_wmf.emf.player.fitted_rectangles"></a>

#### fitted\_rectangles

```python
def fitted_rectangles(rectangles, fit)
```

Region rectangles are reference-device pixels; fit them like points.

<a id="pillow_wmf.emf.player.emf_plus_dual"></a>

#### emf\_plus\_dual

```python
def emf_plus_dual(record: variable.Comment) -> bool | None
```

The dual flag of an EMF+ header comment, or None for other comments.

<a id="pillow_wmf.emf.player.embedded_metafile"></a>

#### embedded\_metafile

```python
def embedded_metafile(record: variable.Comment)
```

The output rectangle and EMF bytes of a GDIC multi-format comment, or None.

The first format with the enhanced-metafile signature is used; offsets
count from the start of the comment data.

<a id="pillow_wmf.emf.player.play"></a>

#### play

```python
def play(metafile: Metafile,
         backend: GDI,
         *,
         strict: bool = False,
         limits: Limits | None = None,
         rect: tuple[int, int, int, int] | None = None,
         comment: Callable[[int, variable.Comment], None] | None = None,
         parent: tuple[float, float, float, float, float, float] | None = None,
         depth: int = 0) -> tuple[Omission, ...]
```

Play into a supplied context; return diagnostics for unsupported work.

The picture frame is fitted to ``rect`` in the backend's device pixels;
the default is the frame's own size in header device pixels at the
origin. Playback starts as natively: the clip becomes the meta region,
stock objects and attributes are reset, and when the backend answers
``get_clip_box``, transfers and region painting whose record bounds miss
the widened clip box are skipped. ``comment``
receives every EMR_COMMENT record with its index, for a front-end that
interprets EMF+ or other comment payloads.

A GDIC multi-format comment carrying an enhanced metafile plays it as
PlayEnhMetaFile would: its frame is fitted to the comment's output
rectangle in this metafile's logical units, under the current world
transform (``parent``), inside a saved DC.

<a id="pillow_wmf.emf.variable"></a>

# pillow\_wmf.emf.variable

Variable-length vector, comment, palette, font, clipping and EOF records.

<a id="pillow_wmf.emf.variable.default_padding"></a>

#### default\_padding

```python
def default_padding(padding: bytes) -> bytes | None
```

None for the zero padding a writer would produce, else the exact bytes.

<a id="pillow_wmf.emf.variable.PointsRecord"></a>

## PointsRecord Objects

```python
@dataclass(frozen=True)
class PointsRecord(Record)
```

Bounds, a point count and points: MS-EMF 2.3.5 poly records.

<a id="pillow_wmf.emf.variable.PolyPointsRecord"></a>

## PolyPointsRecord Objects

```python
@dataclass(frozen=True)
class PolyPointsRecord(Record)
```

Bounds, per-figure counts and concatenated points.

<a id="pillow_wmf.emf.variable.PolyDrawRecord"></a>

## PolyDrawRecord Objects

```python
@dataclass(frozen=True)
class PolyDrawRecord(Record)
```

Bounds, points and one PT_* type byte per point, padded to a DWORD.

<a id="pillow_wmf.emf.variable.Comment"></a>

## Comment Objects

```python
@register

@dataclass(frozen=True)
class Comment(Record)
```

EMR_COMMENT. The payload, including any EMF+ records, stays opaque.

<a id="pillow_wmf.emf.variable.ExtSelectClipRgn"></a>

## ExtSelectClipRgn Objects

```python
@register

@dataclass(frozen=True)
class ExtSelectClipRgn(Record)
```

Region mode and RegionData bytes (MS-EMF 2.2.24), kept undecoded.

<a id="pillow_wmf.emf.variable.ExtCreateFontIndirectW"></a>

## ExtCreateFontIndirectW Objects

```python
@register

@dataclass(frozen=True)
class ExtCreateFontIndirectW(Record)
```

A LogFont followed by any LogFontEx, Panose or design-vector extension.

The extension is kept as bytes: its layout depends on the record size and
on a signature that only design-vector fonts carry (MS-EMF 2.3.7.8).

<a id="pillow_wmf.emf.variable.Eof"></a>

## Eof Objects

```python
@register

@dataclass(frozen=True)
class Eof(Record)
```

EMR_EOF: an optional final palette and a copy of the record size.

``size_last`` of None means the actual record size; canonical output
always writes the actual size.

<a id="pillow_wmf.emf.variable.RegionRecord"></a>

## RegionRecord Objects

```python
@dataclass(frozen=True)
class RegionRecord(Record)
```

Bounds, optional fixed fields, then RegionData bytes (MS-EMF 2.2.24).

<a id="pillow_wmf.emf.variable.GradientFill"></a>

## GradientFill Objects

```python
@register

@dataclass(frozen=True)
class GradientFill(Record)
```

TriVertex objects (x, y, red, green, blue, alpha) and rectangle or triangle indexes.

Native recording reserves twelve bytes per mesh in every mode: rectangle
index pairs are packed, followed by four unused bytes per rectangle.
Native playback rejects a rectangle record without that space.

<a id="pillow_wmf.emf.variable.GradientFill.reserved"></a>

#### reserved

```python
@property
def reserved() -> int
```

Unused bytes after rectangle indexes; explicit ``padding`` may differ, as read.

<a id="pillow_wmf.emf.loader"></a>

# pillow\_wmf.emf.loader

Load EMF data for rendering: identify it from its header, then play it.

<a id="pillow_wmf.emf.loader.FRAME_UNITS_PER_INCH"></a>

#### FRAME\_UNITS\_PER\_INCH

The frame is in 0.01 mm.

<a id="pillow_wmf.emf.loader.accepts"></a>

#### accepts

```python
def accepts(prefix: bytes) -> bool
```

An EMR_HEADER record, with the EMF signature once the prefix reaches it.

<a id="pillow_wmf.emf.loader.placement"></a>

#### placement

```python
def placement(header: bytes) -> Placement
```

The picture frame, and its size in reference-device pixels as the default.

<a id="pillow_wmf.emf.loader.read"></a>

#### read

```python
def read(data: bytes, limits: Limits | None = None) -> Metafile
```

Read for playback: records end at an invalid record size, as natively.

<a id="pillow_wmf.emf.loader.play_into"></a>

#### play\_into

```python
def play_into(context,
              data: bytes,
              area: Placement | None,
              limits: Limits | None = None) -> None
```

Render completely, fitting the picture frame to the whole context.

Unsupported drawing raises rather than leaving partial art.

<a id="pillow_wmf.emf.loader.fit"></a>

#### fit

```python
def fit(metafile: Metafile, context, limits: Limits | None = None) -> None
```

Play completely into a fresh context, its frame fitted to the whole surface.

<a id="pillow_wmf.emf.file"></a>

# pillow\_wmf.emf.file

EMF file framing and preserving/canonical serialization.

<a id="pillow_wmf.emf.file.HEADER_SIZE"></a>

#### HEADER\_SIZE

88: the base Header object

<a id="pillow_wmf.emf.file.EXTENSION1_SIZE"></a>

#### EXTENSION1\_SIZE

cbPixelFormat, offPixelFormat, bOpenGL

<a id="pillow_wmf.emf.file.EXTENSION2_SIZE"></a>

#### EXTENSION2\_SIZE

MicrometersX, MicrometersY

<a id="pillow_wmf.emf.file.accepts"></a>

#### accepts

```python
def accepts(prefix: bytes) -> bool
```

Whether bytes start with an EMR_HEADER record carrying the EMF signature.

<a id="pillow_wmf.emf.file.Header"></a>

## Header Objects

```python
@dataclass(frozen=True)
class Header()
```

EMR_HEADER, MS-EMF 2.3.4.2.

``extra`` holds every byte after the base header: the optional extension
fields, the description and the pixel format descriptor, addressed by the
offsets the record itself declares.

<a id="pillow_wmf.emf.file.Header.create"></a>

#### create

```python
@classmethod
def create(cls,
           bounds,
           frame,
           *,
           device: ReferenceDevice = REFERENCE_DEVICE,
           description: str | None = None)
```

A header with both extensions and an optional UTF-16LE description.

A description conventionally names the application and the picture,
each terminated by NUL, with a final extra NUL.

<a id="pillow_wmf.emf.file.Header.description"></a>

#### description

```python
@property
def description() -> str | None
```

The description text, or None when absent or outside the record.

<a id="pillow_wmf.emf.file.Header.pixel_format"></a>

#### pixel\_format

```python
@property
def pixel_format() -> bytes | None
```

The raw PixelFormatDescriptor, or None when absent or outside the record.

<a id="pillow_wmf.emf.file.object_capacity"></a>

#### object\_capacity

```python
def object_capacity(records) -> int
```

Handle-table size: one past the highest slot any record creates.

Slot 0 is reserved for the metafile itself, so the minimum is 1.

<a id="pillow_wmf.emf.file.Metafile"></a>

## Metafile Objects

```python
@dataclass(frozen=True)
class Metafile()
```

A header and its records; ``stopped_at`` is the byte offset of an
invalid record size where a playback read ended, without EOF.

<a id="pillow_wmf.emf.file.Metafile.build"></a>

#### build

```python
@classmethod
def build(cls,
          records,
          *,
          bounds=(0, 0, -1, -1),
          frame=(0, 0, -1, -1),
          device: ReferenceDevice = REFERENCE_DEVICE,
          description: str | None = None)
```

Build a new stream, appending EOF and calculating header accounting.

``bounds`` is the inclusive device-pixel bounding box and ``frame``
the picture frame in 0.01 mm. Neither is derived from the records.

<a id="pillow_wmf.emf.file.Metafile.to_bytes"></a>

#### to\_bytes

```python
def to_bytes(*, canonical: bool = False) -> bytes
```

Preserve metadata by default; canonical=True recomputes accounting.

Canonical output rewrites the header's byte, record, handle and
palette counts and the EOF size copy. Trailing file bytes are retained
but excluded from the canonical byte count.

<a id="pillow_wmf.emf.file.Metafile.from_bytes"></a>

#### from\_bytes

```python
@classmethod
def from_bytes(cls,
               data: bytes,
               *,
               limits: Limits | None = None,
               stop_at_invalid_size: bool = False)
```

Decode a stream; every record must be well formed.

With ``stop_at_invalid_size``, as native playback does, an invalid
record size ends the records instead, and ``stopped_at`` names it.
Such a metafile plays but does not encode.

<a id="pillow_wmf.emf.recorder"></a>

# pillow\_wmf.emf.recorder

Record GDI calls into EMF the way a native enhanced-metafile DC does.

Unlike the WMF recorder, which writes one record per call, an EMF recording
DC is emulated: Windows rewrites some calls as it records them, and the
header summarizes the drawing.

- Objects are written lazily. A created pen, brush, font or palette gets its
  creation record and the lowest free 1-based slot when it is first
  selected; an object that is never selected never appears, nor does its
  deletion. Stock objects are selected as ``0x80000000 | index``.
- In GM_COMPATIBLE, box shapes become lower-right inclusive: the right and
  bottom edges are mapped to device pixels, moved in by one, and mapped
  back.
- Point records use their 16-bit forms whenever every coordinate fits.
- Records with a bounds field, and the header, carry inclusive device
  bounds. Regions are written inline as region data, never as objects.

The recording DC starts in MM_TEXT and GM_COMPATIBLE on ``device``. Text
records as EMR_EXTTEXTOUTW, measured with the recorder's fonts; see
``docs/emf.md``.

<a id="pillow_wmf.emf.recorder.region_data"></a>

#### region\_data

```python
def region_data(rectangles) -> bytes
```

A RegionData object (MS-EMF 2.2.24) holding ``rectangles`` as given.

<a id="pillow_wmf.emf.recorder.device_bitmap"></a>

#### device\_bitmap

```python
def device_bitmap(bitmap) -> tuple[bytes, bytes]
```

The (BitmapInfo, bits) a recording DC writes for a source DC's bitmap.

GetDIBits re-encodes it bottom-up with zero padding and its image size.
Indexed bitmaps carry a full 2^depth colour table, padded with zeros,
and declare none used; 16- and 32-bit samples are written as
BI_BITFIELDS with their masks (5-5-5 and 8-8-8 by default).

<a id="pillow_wmf.emf.recorder.mask_bitmap"></a>

#### mask\_bitmap

```python
def mask_bitmap(bitmap) -> tuple[bytes, bytes]
```

A 1-bpp mask as written: no colour table, bottom-up, DIB_PAL_INDICES.

<a id="pillow_wmf.emf.recorder.packed_bitmap"></a>

#### packed\_bitmap

```python
def packed_bitmap(bitmap) -> tuple[bytes, bytes]
```

A packed DIB re-encoded as CreateDIBPatternBrushPt records it.

<a id="pillow_wmf.emf.recorder._Object"></a>

## \_Object Objects

```python
@dataclass
class _Object()
```

<a id="pillow_wmf.emf.recorder._Object.create"></a>

#### create

A function from slot to creation record, for written kinds.

<a id="pillow_wmf.emf.recorder.Recorder"></a>

## Recorder Objects

```python
class Recorder(TraceContext)
```

A recording DC emulator producing native-shaped EMF records.

<a id="pillow_wmf.emf.recorder.Recorder.bounds"></a>

#### bounds

```python
@property
def bounds() -> Rect
```

The inclusive device bounds of everything recorded, or (0, 0, -1, -1).

<a id="pillow_wmf.emf.recorder.Recorder.frame"></a>

#### frame

```python
def frame() -> Rect
```

The picture frame native recording derives from the bounds, in 0.01 mm.

<a id="pillow_wmf.emf.fixed"></a>

# pillow\_wmf.emf.fixed

Fixed-field records, declared as a table. Field order follows MS-EMF 2.3.

<a id="pillow_wmf.emf.system"></a>

# pillow\_wmf.emf.system

Colour management, OpenGL, escape and font-linking records.

Their payloads are carried as bytes; these records do not draw on a bitmap
DC, or depend on device resources outside the metafile.

<a id="pillow_wmf.emf.system.ProfileRecord"></a>

## ProfileRecord Objects

```python
@dataclass(frozen=True)
class ProfileRecord(Record)
```

A profile name followed by profile data.

<a id="pillow_wmf.emf.system.SetLinkedUFIs"></a>

## SetLinkedUFIs Objects

```python
@register

@dataclass(frozen=True)
class SetLinkedUFIs(Record)
```

UniversalFontId (checksum, index) pairs and 8 reserved bytes.

<a id="pillow_wmf.emf"></a>

# pillow\_wmf.emf

EMF reader/writer and player. Import record classes from fixed, variable, bitmaps, text and system.

<a id="pillow_wmf.emf.bitmaps"></a>

# pillow\_wmf.emf.bitmaps

Bitmap transfers, masked and blended transfers, bitmap brushes and extended pens.

Each record addresses a BitmapInfo header and pixel bits by record offset.
Both stay undecoded bytes here.

<a id="pillow_wmf.emf.bitmaps.BitmapRecord"></a>

## BitmapRecord Objects

```python
class BitmapRecord(OffsetRecord)
```

<a id="pillow_wmf.emf.bitmaps.BitmapRecord.bitmap_info"></a>

#### bitmap\_info

```python
@property
def bitmap_info() -> bytes
```

The BitmapInfo header and colour table, or b"" when absent.

<a id="pillow_wmf.emf.bitmaps.MaskedBitmapRecord"></a>

## MaskedBitmapRecord Objects

```python
class MaskedBitmapRecord(BitmapRecord)
```

<a id="pillow_wmf.emf.bitmaps.MaskedBitmapRecord.mask_info"></a>

#### mask\_info

```python
@property
def mask_info() -> bytes
```

The mask's BitmapInfo, or b"" when the record has no mask.

<a id="pillow_wmf.emf.bitmaps.ExtCreatePen"></a>

## ExtCreatePen Objects

```python
@register

@dataclass(frozen=True)
class ExtCreatePen(BitmapRecord)
```

EMR_EXTCREATEPEN with its LogPenEx; a pattern brush bitmap may follow.

<a id="pillow_wmf.wmf.records"></a>

# pillow\_wmf.wmf.records

Record envelopes and the explicit typed-record registry.

Unknown records stay opaque. Known records retain their original function word
and any uninterpreted trailing bytes independently of their decoded fields.

<a id="pillow_wmf.wmf.objects"></a>

# pillow\_wmf.wmf.objects

Wire-level graphics structures. Bitmap pixels are deliberately undecoded.

<a id="pillow_wmf.wmf.constants"></a>

# pillow\_wmf.wmf.constants

WMF record function values, MS-WMF 2.1.1.1.

<a id="pillow_wmf.wmf.player"></a>

# pillow\_wmf.wmf.player

Translate WMF records to backend calls without rasterizing or decoding text.

<a id="pillow_wmf.wmf.player.play"></a>

#### play

```python
def play(metafile: Metafile,
         backend: GDI,
         *,
         strict: bool = False,
         limits: Limits | None = None) -> tuple[Omission, ...]
```

Play into a supplied context; return diagnostics for unsupported work.

The caller owns the backend and its initial state. No implicit drawing-state
reset, object deletion, or source-byte rewrite is inserted into the trace.
Unsupported creations occupy their WMF slots to prevent handle aliasing.

<a id="pillow_wmf.wmf.variable"></a>

# pillow\_wmf.wmf.variable

Variable-length vector, text, object and escape records.

<a id="pillow_wmf.wmf.bindings"></a>

# pillow\_wmf.wmf.bindings

Explicit WMF/GDI bindings. File handle indexes never cross into a backend.

<a id="pillow_wmf.wmf.embedded"></a>

# pillow\_wmf.wmf.embedded

The enhanced metafile that GetWinMetaFileBits embeds in WMF comments.

GetWinMetaFileBits writes the source EMF into META_ESCAPE_ENHANCED_METAFILE
records (MS-WMF 2.3.6.4) before the converted drawing records, and
SetWinMetaFileBits returns that EMF unchanged instead of converting the WMF
records when the wrapper is intact:

* the comments are the first records and follow each other directly;
* every one has the WMFC identifier and comment type 1, the same record count
  and total size, at most 8,192 data bytes, and a remaining byte count that
  matches the bytes still to come; the data adds up to the total;
* the 16-bit sum of every WORD of the WMF, after any placeable header, is
  zero. The first comment's Checksum field is set so that it is, which makes
  the check fail when any record changed after conversion.

Any other wrapper, or drawing before it, leaves the WMF records as the picture.
PlayMetaFile always plays the records and ignores the comments.

<a id="pillow_wmf.wmf.embedded.enhanced_metafile"></a>

#### enhanced\_metafile

```python
def enhanced_metafile(source: bytes, metafile: Metafile) -> bytes | None
```

The embedded EMF bytes SetWinMetaFileBits would use, or None.

``source`` is the WMF that ``metafile`` was read from, without a
placeable header. The EMF itself is not validated here.

<a id="pillow_wmf.wmf.loader"></a>

# pillow\_wmf.wmf.loader

Load WMF data for rendering: identify it from its headers, then play it.

<a id="pillow_wmf.wmf.loader.placement"></a>

#### placement

```python
def placement(header: bytes) -> Placement | None
```

Validate the headers; return the placeable area when it is usable.

Plain WMFs have no physical size. Empty or reversed placeable bounds, or
a zero unit density, leave the file without one too.

<a id="pillow_wmf.wmf.loader.read"></a>

#### read

```python
def read(data: bytes, limits: Limits | None = None) -> Metafile
```

Read for an explicitly sized DC; the placeable wrapper is not GDI data.

Keep codec validation strict for callers inspecting the wrapper. Native
playback receives only the enclosed WMF, independent of wrapper checksum,
physical units or suggested bounds. Byte limits still include the wrapper.

<a id="pillow_wmf.wmf.loader.picture"></a>

#### picture

```python
def picture(
        data: bytes,
        limits: Limits | None = None
) -> tuple[Metafile, EnhancedMetafile | None]
```

Read the WMF and the embedded EMF that replaces its records, if any.

An intact GetWinMetaFileBits wrapper (see ``embedded``) whose data reads
as an EMF is the picture, as SetWinMetaFileBits returns it; otherwise the
WMF records are. Choosing before drawing means a damaged wrapper falls
back to the records without partial art from either representation.

<a id="pillow_wmf.wmf.loader.play_into"></a>

#### play\_into

```python
def play_into(context,
              data: bytes,
              area: Placement | None,
              limits: Limits | None = None) -> None
```

Render completely into a fresh context.

An embedded EMF chosen by ``picture`` is fitted to the whole context, as
EMF loading does. Otherwise the records play with any placement mapped
onto the context; records can override that initial mapping. Unsupported
drawing raises rather than leaving partial art.

<a id="pillow_wmf.wmf.file"></a>

# pillow\_wmf.wmf.file

WMF file framing and preserving/canonical serialization.

<a id="pillow_wmf.wmf.file.Header"></a>

## Header Objects

```python
@dataclass(frozen=True)
class Header()
```

<a id="pillow_wmf.wmf.file.Header.read"></a>

#### read

```python
@classmethod
def read(cls, reader: Reader, limits: Limits) -> "Header"
```

Read and validate the 18-byte header that precedes the records.

<a id="pillow_wmf.wmf.file.Metafile"></a>

## Metafile Objects

```python
@dataclass(frozen=True)
class Metafile()
```

<a id="pillow_wmf.wmf.file.Metafile.build"></a>

#### build

```python
@classmethod
def build(cls,
          records,
          *,
          placeable: PlaceableHeader | None = None,
          version: int = 0x0300)
```

Build a new stream, inserting EOF and calculating header accounting.

Direct records may intentionally contain semantically invalid handle
references for test fixtures. Use Recorder for checked handle lifetimes.

<a id="pillow_wmf.wmf.file.Metafile.to_bytes"></a>

#### to\_bytes

```python
def to_bytes(*, canonical: bool = False) -> bytes
```

Preserve metadata by default; canonical=True recomputes file sizes.

Trailing file bytes are retained but excluded from canonical stream size.
Reserved/padding bytes in records remain explicit data in either mode.

<a id="pillow_wmf.wmf.recorder"></a>

# pillow\_wmf.wmf.recorder

Record GDI commands into WMF with deterministic file-handle allocation.

<a id="pillow_wmf.wmf.recorder.Recorder"></a>

## Recorder Objects

```python
class Recorder(TraceContext)
```

A checked command recorder, not a rendering device-context emulator.

Use direct Record construction for reserved fields, unknown opcodes and
intentionally invalid test cases. Public calls use logical backend handles.

<a id="pillow_wmf.wmf.adapters"></a>

# pillow\_wmf.wmf.adapters

Translate logical GDI objects into representable WMF wire objects.

<a id="pillow_wmf.wmf.binary"></a>

# pillow\_wmf.wmf.binary

Compatibility imports for shared bounded binary helpers.

<a id="pillow_wmf.wmf.fixed"></a>

# pillow\_wmf.wmf.fixed

Fixed-field records. Field order follows MS-WMF, not the GDI argument order.

<a id="pillow_wmf.wmf"></a>

# pillow\_wmf.wmf

WMF reader/writer. Import record classes from fixed, variable and bitmaps.

<a id="pillow_wmf.wmf.bitmaps"></a>

# pillow\_wmf.wmf.bitmaps

Bitmap transfer envelopes; BitmapData explicitly preserves opaque pixels.

<a id="pillow_wmf.wmf.bitmaps.Blit"></a>

## Blit Objects

```python
@dataclass(frozen=True)
class Blit(Record)
```

<a id="pillow_wmf.wmf.bitmaps.Blit.function"></a>

#### function

```python
def function(canonical: bool = False) -> int
```

Encode source presence in the function word's size byte.

Readers detect a source-less blit by a high byte equal to the payload
size in words (RecordSize == (RecordFunction >> 8) + 3), so it must
count any trailing words too.

<a id="pillow_wmf.font"></a>

# pillow\_wmf.font

Pinned font bytes, device metrics, FreeType realization and glyph masks.

<a id="pillow_wmf.font.GlyphCache"></a>

## GlyphCache Objects

```python
class GlyphCache(dict)
```

Least-recently-used glyph masks for one realized font, bounded in bytes.

Evicted glyphs are re-rendered identically on demand. The most recent
glyph is always retained, even when it alone exceeds the budget.

<a id="pillow_wmf.font.RasterFont"></a>

## RasterFont Objects

```python
@dataclass
class RasterFont()
```

Glyph generation is independent of GDI alignment and DC state.

<a id="pillow_wmf.font.RasterFont.glyph_index"></a>

#### glyph\_index

```python
def glyph_index(index, max_pixels)
```

Realize a physical glyph without character mapping or font linking.

<a id="pillow_wmf.font.whole_em"></a>

#### whole\_em

```python
def whole_em(size, units_per_em) -> int
```

The scaler's whole-pixel em: the pixels per notional unit held in
16.16, times the em square, rounded.

<a id="pillow_wmf.font.default_em_height"></a>

#### default\_em\_height

```python
def default_em_height(m21, m22) -> Fraction
```

The logical em of a zero font height: the device's 16 pixel default
through the world y axis (whose device image is (m21, m22)), rounded to
whole logical units with GDI's single-precision arithmetic.

<a id="pillow_wmf.font.FontFace"></a>

## FontFace Objects

```python
class FontFace()
```

A pinned font face with its Windows metrics, not Pillow's metrics.

TrueType, CFF and CFF2 outlines are accepted; FreeType rasterizes CFF
glyphs, and a variable font draws its default instance.

<a id="pillow_wmf.font.FontFace.bundled_wingdings"></a>

#### bundled\_wingdings

```python
@classmethod
def bundled_wingdings(cls)
```

Load the prebuilt Unicode Wingdings fallback; selection stays explicit.

<a id="pillow_wmf.font.FontFace.bundled_symbol"></a>

#### bundled\_symbol

```python
@classmethod
def bundled_symbol(cls)
```

Wine's unmodified Symbol face, retaining its legacy symbol cmap.

<a id="pillow_wmf.font.FontFace.realize"></a>

#### realize

```python
def realize(request,
            scale,
            *,
            missing_glyph="notdef",
            advanced=False,
            aspect=1)
```

Classic compatible-mode realization; natural width follows height.

In GM_ADVANCED the world transform stretches the glyphs: a natural
width follows the horizontal scale and the height the vertical one,
the width also multiplied by ``aspect`` (a metafile text record's
font transform).

<a id="pillow_wmf.color_engine"></a>

# pillow\_wmf.color\_engine

The colour engine native HALFTONE stretching uses for colourfulness, tint and illuminants.

These adjustments mix channels, so native GDI realizes them with a colour
map instead of per-channel tables:

1. Each pixel is quantized to 5 bits per channel with an ordered dither. A
   channel byte ``v`` becomes ``(256 + round(v * 7935 / 255) - d) >> 8``
   with one threshold ``d`` per pixel from a 66 x 65 table (``DITHER``)
   shared by the three channels. Where the dither starts depends on the
   stretch; see ``TransferPreparation._engine_source``.
2. The three 5-bit indexes select one of 32**3 map entries. Each entry is
   the node colour ``(r, g, b) / 31`` converted to CIE XYZ with the sRGB
   primaries and the adjustment's illuminant as white, then to CIE L*u*v*,
   where colourfulness scales and tint rotates the chroma, and back to XYZ
   and sRGB under the D65 device white. Out-of-gamut results are rescaled
   into range, and channels are rounded to bytes.
3. The per-channel tables of ``ColorAdjustment`` (gamma, contrast and the
   rest) then apply to the mapped colours.

The arithmetic is the engine's fixed point: decimals scaled by 10**6
(FD6), with magnitudes rounded half up. Cube roots go through FD6 base-10
logarithms, interpolated per tenth of a mantissa unit between six-digit
values of log10. The thresholds reproduce native output for every 8-bit
sample; ``probe-windows-color-engine.py`` measures them.

<a id="pillow_wmf.color_engine.uses_engine"></a>

#### uses\_engine

```python
def uses_engine(colorfulness: int, tint: int, illuminant: int) -> bool
```

Whether native stretching maps colours through the engine.

<a id="pillow_wmf.color_engine.div_int"></a>

#### div\_int

```python
def div_int(a: int, b: int) -> int
```

An FD6 value over a plain integer, rounded half up.

<a id="pillow_wmf.color_engine.dot"></a>

#### dot

```python
def dot(products, divisor: int = 0) -> int
```

A sum of FD6 products over 10**6, or over ``divisor`` when one is given.

<a id="pillow_wmf.color_engine.log10"></a>

#### log10

```python
def log10(x: int) -> int
```

The FD6 base-10 logarithm of a positive FD6 value.

<a id="pillow_wmf.color_engine.antilog"></a>

#### antilog

```python
def antilog(value: int) -> int
```

The FD6 power of ten of an FD6 logarithm below one.

<a id="pillow_wmf.color_engine.colour_lookup"></a>

#### colour\_lookup

```python
@lru_cache(maxsize=8)
def colour_lookup(colorfulness: int, tint: int,
                  illuminant: int) -> ColourLookup
```

Share visited RGB nodes across transfers with the same adjustment.

<a id="pillow_wmf.color_engine.colour_map"></a>

#### colour\_map

```python
def colour_map(colorfulness: int, tint: int, illuminant: int) -> bytes
```

Materialize the 32**3 mapped colours as RGB bytes, red index fastest.

<a id="pillow_wmf.color_engine.MappedBitmap"></a>

## MappedBitmap Objects

```python
class MappedBitmap()
```

A source bitmap seen through the engine, dithered as native scans are read.

Source pixel (x, y) takes dither column ``x + column`` and row
``row + step * y``; a vertically flipped destination reads its rows in
reverse dither order. Rows outside the bitmap repeat its nearest edge
row, each with its own dither row, as re-read scans do.

<a id="pillow_wmf.color_engine.MappedView"></a>

## MappedView Objects

```python
class MappedView()
```

A filtered destination view mapped through the engine at destination positions.

View pixel (x, y) lands on destination column ``column + x_step * x`` and
row ``row + y_step * y``; ``phase_x`` shifts the dither column.

<a id="pillow_wmf.widener"></a>

# pillow\_wmf.widener

Native path widening: the exact outlines WidenPath builds.

Each figure is walked line by line. A Bézier is flattened as it is walked:
its first piece takes the curve's start tangent and its last piece the end
tangent as the direction that chooses pen vectors, and the joints between
its pieces are always round. Every other joint uses the pen's own join.

Two point lists grow on either side of the figure. Each line contributes a
vector on its left (``+``) and right (``-``) side: the pen perpendicular, or,
for round joins and caps of a pen with round joins and round or square caps,
the rounded pen vertex the line's direction selects (its draw vertex). A
closed figure becomes its left side and its reversed right side; an open one
becomes a single outline, its start cap first and its right side reversed
last. Round joins and caps walk pen vertices between draw vertices, moved one
unit toward the vertex when the joint lies on a whole pixel.

<a id="pillow_wmf.widener._Widener"></a>

## \_Widener Objects

```python
class _Widener()
```

<a id="pillow_wmf.widener._Widener.figure"></a>

#### figure

```python
def figure(segments: tuple[StrokeSegment, ...],
           closed: bool,
           seam: int = 0,
           *,
           dash: bool = False) -> None
```

Widen one figure of segments carrying native directions and joint kinds.

A ``seam`` is the closing joint of a closed figure whose last dash runs
on into its first: the right side up to it is moved to the front. A
``dash`` of zero length still has caps, in its segment's direction.

<a id="pillow_wmf.widener.segments"></a>

#### segments

```python
def segments(path) -> tuple[StrokeSegment, ...]
```

A device path's flattened segments as the native widener walks them.

A Bézier's first piece takes its start tangent and its last piece its end
tangent (or the piece's own chord where that is zero), and the joints
between its pieces are curve joints.

<a id="pillow_wmf.widener.widen"></a>

#### widen

```python
def widen(shape: PenShape, paths: Iterable) -> list[tuple[list[Point], bool]]
```

WidenPath's figures for device paths (``DevicePath``) widened by ``shape``.

<a id="pillow_wmf.widener.dashes"></a>

#### dashes

```python
def dashes(shape: PenShape,
           figure: tuple[StrokeSegment, ...],
           pattern,
           *,
           closed=False)
```

A styled pen's dashes of one figure, as the native styler walks it.

Each line is measured in whole world units, in single precision; style
lengths are consumed along it, a dash ending where its length runs out
(at the line's end included) and a gap only strictly inside the line.
Dash ends lie on the line by its unit vector. A dash keeps the direction,
chord and joint kinds of the lines it covers.

Returns ``(segments, closed, seam, dash)`` figures. A closed figure drawn
as one dash stays closed; one whose last dash is still drawing at the
close runs that dash on into its first, ``seam`` being the closing joint.

<a id="pillow_wmf.widener.widen_dashes"></a>

#### widen\_dashes

```python
def widen_dashes(shape: PenShape, figures)
```

WidenPath's figures for dashed figures from ``dashes``.

<a id="pillow_wmf.render"></a>

# pillow\_wmf.render

Complete WMF or EMF rendering; use ``play`` when collecting omissions is required.

<a id="pillow_wmf.render.render"></a>

#### render

```python
def render(
        data: bytes,
        size: tuple[int, int],
        *,
        fonts: FontCollection | None = None,
        background=(255, 255, 255),
        limits: Limits | None = None,
        max_bitmap_pixels: int = DEFAULT_MAX_BITMAP_PIXELS,
        max_geometry_points: int = DEFAULT_MAX_GEOMETRY_POINTS) -> Image.Image
```

Render to an RGB image, raising if any record cannot be rendered.

Size is the output canvas in pixels. WMF playback uses the file's mapping
calls; neither placeable bounds nor drawing bounds implicitly fit the
image. EMF playback fits the picture frame to the whole canvas, as
PlayEnhMetaFile does with that rectangle. A WMF that carries an intact
embedded EMF, as GetWinMetaFileBits writes it, renders that EMF instead
of its records, as SetWinMetaFileBits would return it.
Fonts are supplied explicitly. For partial rendering with diagnostics, use
``play(metafile, context, strict=False)`` and inspect its omissions instead.

<a id="pillow_wmf.embolden"></a>

# pillow\_wmf.embolden

TrueType synthetic emboldening as the native rasterizer applies it.

GDI simulates a bold weight on a face that lacks one by moving outline points
in 26.6 device space, y up, after grid fitting and before scan conversion:

- each point's two adjacent edges are offset horizontally (and vertically,
  for a vertical strength) by the strength, toward the side they face;
- the point moves to where the offset edges meet, clamped to the strength;
- the whole outline then moves by the strength's left and lower parts.

A one-pixel horizontal strength takes a shortcut: edges running downward (the
right-hand side of the font's clockwise outlines) move right by the
strength's right part, edges running upward stay. Contours with fewer than
three points stay as they are, and consecutive coincident points move
together. All arithmetic is the rasterizer's integer arithmetic.

<a id="pillow_wmf.embolden.embolden"></a>

#### embolden

```python
def embolden(contours,
             x_strength: int,
             y_strength: int = 0,
             *,
             grid_fitted: bool)
```

Embolden contours of (x, y, on) 26.6 points, y up, clockwise outside.

``x_strength`` and ``y_strength`` are whole pixels. A grid-fitted outline
puts a strength's odd pixel on the right and top; otherwise each side
takes half.

<a id="pillow_wmf.clip"></a>

# pillow\_wmf.clip

Immutable region algebra and application clipping.

The bitmap bounds are applied when pixels are written. They must not trim an
application clip: a later OffsetClipRgn can move an off-surface clip into view.

<a id="pillow_wmf.clip.RegionMask"></a>

## RegionMask Objects

```python
@dataclass(frozen=True)
class RegionMask()
```

Finite union of half-open rectangles, indexed as disjoint y bands.

<a id="pillow_wmf.clip.RegionMask.spans"></a>

#### spans

```python
def spans(y)
```

Disjoint half-open intervals on a scan line.

<a id="pillow_wmf.clip.RegionMask.difference"></a>

#### difference

```python
def difference(other)
```

Subtract bands without introducing pixel-sized storage.

<a id="pillow_wmf.clip.RegionMask.with_rectangle"></a>

#### with\_rectangle

```python
def with_rectangle(rectangle: Rectangle)
```

Union with one ordered, non-empty half-open rectangle.

<a id="pillow_wmf.clip.RegionMask.without_rectangle"></a>

#### without\_rectangle

```python
def without_rectangle(rectangle: Rectangle)
```

Difference with one ordered, non-empty half-open rectangle.

<a id="pillow_wmf.clip.RegionMask.clipped"></a>

#### clipped

```python
def clipped(rectangle: Rectangle)
```

Intersection with one ordered, non-empty half-open rectangle.

<a id="pillow_wmf.clip.RegionMask.frame"></a>

#### frame

```python
def frame(width, height, *, point=None)
```

Inner rectangular border: subtract the rectangular erosion.

Dilating the complement includes holes and concave corners, without
exposing the artificial boundaries between a region's scan bands.
Half-integral device thickness represents an odd full footprint;
the extra pixel belongs to the left/top side of the inner border.

<a id="pillow_wmf.clip.ClipRegion"></a>

## ClipRegion Objects

```python
@dataclass(frozen=True)
class ClipRegion()
```

Application clip: ``mask`` (``None`` is unbounded) less ``excluded``.

Intersect and exclude rectangles are folded into the band representation
when applied, so pixel tests never rescan the clip's history. Clipping is
conjunctive, so the folded region is independent of application order.
Once ``mask`` is finite, exclusions are subtracted from it directly.
Rectangles are half-open; an empty or reversed one contains no pixels.

<a id="pillow_wmf.clip.ClipRegion.within"></a>

#### within

```python
def within(bounds: Rectangle) -> RegionMask
```

Resolve the effective clip, meta region included, inside device bounds.

<a id="pillow_wmf.clip.ClipRegion.spans"></a>

#### spans

```python
def spans(y: int, start: int, end: int)
```

Visible half-open runs of ``[start, end)`` on one scan line.

<a id="pillow_wmf.clip.ClipRegion.offset"></a>

#### offset

```python
def offset(dx: int, dy: int) -> "ClipRegion"
```

Move the clip; the meta region stays where it is.

<a id="pillow_wmf.clip.ClipRegion.select"></a>

#### select

```python
def select(region: RegionMask | None) -> "ClipRegion"
```

Replace the clip, keeping the meta region; None selects no clip.

<a id="pillow_wmf.clip.ClipRegion.combine"></a>

#### combine

```python
def combine(region: RegionMask, mode: int, bounds: Rectangle) -> "ClipRegion"
```

ExtSelectClipRgn's RGN_AND, RGN_OR, RGN_XOR and RGN_DIFF.

Without a clip, the current region is the whole device surface.

<a id="pillow_wmf.clip.ClipRegion.with_meta"></a>

#### with\_meta

```python
def with_meta(bounds: Rectangle) -> "ClipRegion"
```

SetMetaRgn: the effective clip becomes the meta region; the clip is reset.

<a id="pillow_wmf.clip.region_outlines"></a>

#### region\_outlines

```python
def region_outlines(rectangles) -> list[list[tuple[int, int]]]
```

The boundary loops of a union of rectangles, corner vertices only.

Native GDI paints a region under a rotating transform by transforming
this outline and filling it, so collinear vertices must be dropped: each
vertex is mapped and rounded on its own.

<a id="pillow_wmf.halftone_fixup"></a>

# pillow\_wmf.halftone\_fixup

Native source scan fixup, before HALFTONE resampling.

FixupColorScan detects alternating 2x2 cells. Extended checker runs collapse to
their rounded mean; otherwise the brighter diagonal is blended with its four
surrounding samples. Decisions use original scans, writes accumulate in scan
order. Border lookahead reflects the adjacent row/pixel, not the edge itself.

<a id="pillow_wmf.trace"></a>

# pillow\_wmf.trace

A non-rendering GDI backend retaining a diagnostic history of requested calls.

This does not emulate mapping, selected-object deletion quirks, clipping,
palette realization or pixel effects.

<a id="pillow_wmf.symbol"></a>

# pillow\_wmf.symbol

Defined byte positions in Windows Symbol's legacy encoding.

The other positions select the missing glyph, including 0xA0 (not Euro) and
0xF0 (not the Apple glyph found in some PostScript-compatible Symbol fonts).
This repertoire is verified through WMF playback and native glyph lookup.
Glyph identities and outlines come from the selected Symbol font's cmap.

<a id="pillow_wmf.gdi_math"></a>

# pillow\_wmf.gdi\_math

Table-based angular arithmetic used by the native GDI Arc constructor.

These are mathematical lookup tables, not drawing-specific correction data.
Angular arithmetic rounds each stage to binary32 before device-coordinate conversion.

<a id="pillow_wmf.gdi_math.circle_control"></a>

#### circle\_control

```python
def circle_control(radius: int, *, upward: bool) -> int
```

GDI's signed 0.32 circle-inset multiply, expressed as a handle length.

The complement of the usual cubic circle coefficient is stored as
0x729d7775, not recomputed from sqrt(2). Arithmetic shifts preserve the
oriented rounding used by ellipse, rounded-rectangle and pen constructors.

<a id="pillow_wmf.gdi_math.atan2_degrees"></a>

#### atan2\_degrees

```python
def atan2_degrees(y: float, x: float) -> float
```

Reduce to the arctangent table's [0, 1] ratio interval.

<a id="pillow_wmf.gdi_math.sincos_degrees"></a>

#### sincos\_degrees

```python
def sincos_degrees(angle: float, *, accurate=False) -> tuple[float, float]
```

Return (sine, cosine), with quadrant signs and FLOAT results.

<a id="pillow_wmf.gdi_math.arc_control_normals"></a>

#### arc\_control\_normals

```python
def arc_control_normals(first: float, last: float, start, end)
```

Intersect endpoint tangents and blend their FLOAT control normals.

<a id="pillow_wmf.bitmap16"></a>

# pillow\_wmf.bitmap16

Legacy device-dependent bitmap storage, independent of DIB headers.

<a id="pillow_wmf.bitmap16.encode_bitmap16"></a>

#### encode\_bitmap16

```python
def encode_bitmap16(width,
                    height,
                    samples,
                    *,
                    depth=1,
                    pattern=False,
                    native_pattern=False)
```

Write WORD rows without a colour table.

``pattern=True`` writes the documented 32-byte Pattern Object header.
Add ``native_pattern=True`` for Windows' 36-byte playback layout.

<a id="pillow_wmf.palette"></a>

# pillow\_wmf.palette

Logical palette objects for the RGB reference device.

DC snapshots retain an object reference, not a copy of its mutable entries.
There is no display-wide hardware palette to animate on this device.

<a id="pillow_wmf.raster"></a>

# pillow\_wmf.raster

GDI rasterization into a Pillow RGB image.

<a id="pillow_wmf.raster.ParallelogramTransfer"></a>

## ParallelogramTransfer Objects

```python
@dataclass(frozen=True)
class ParallelogramTransfer()
```

A source rectangle bound for a 28.4 parallelogram, with an optional mask test.

<a id="pillow_wmf.raster.div255"></a>

#### div255

```python
def div255(value: int) -> int
```

GDI's rounded division by 255.

<a id="pillow_wmf.raster.alpha_channel"></a>

#### alpha\_channel

```python
def alpha_channel(source, destination, source_alpha, constant)
```

One channel of AlphaBlend's source-over with premultiplied alpha.

The constant scales the source alpha, then both premultiplied terms are
rounded separately; this matches native output with and without
per-pixel alpha, at full and partial constant alpha.

<a id="pillow_wmf.raster.MaskedPattern"></a>

## MaskedPattern Objects

```python
@dataclass(frozen=True)
class MaskedPattern()
```

A source-less MaskBlt's arguments, mask and background ROP.

<a id="pillow_wmf.raster.RasterContext"></a>

## RasterContext Objects

```python
class RasterContext(ExecutionContext[DrawingState])
```

Draw the currently supported GDI calls into an RGB Pillow image.

Unsupported modes and primitives raise rather than silently draw an
approximate image. Playback with ``strict=True`` exposes that boundary.

<a id="pillow_wmf.raster.RasterContext.image"></a>

#### image

```python
@property
def image()
```

The live canvas owned by ``surface``.

<a id="pillow_wmf.raster.RasterContext.get_clip_box"></a>

#### get\_clip\_box

```python
def get_clip_box()
```

GetClipBox: the effective clip's bounding box in logical units, or None when empty.

A rotating or shearing transform maps the box's four corners back and
bounds them; otherwise the two corners map back to their nearest
logical points.

<a id="pillow_wmf.raster.RasterContext.measure_text"></a>

#### measure\_text

```python
def measure_text(args)
```

What a recording DC derives from text output.

Returns the UTF-16 text, the logical advance of each character (the
explicit advances when given), the exclusive device box the run
covers, and the logical and 28.4 current position it leaves.

<a id="pillow_wmf.halftone_scan"></a>

# pillow\_wmf.halftone\_scan

HALFTONE source addressing, separate from filter weights and arithmetic.

These are random-access descriptions of the native scan readers: evaluating a
destination pixel out of order must not change the reader's history. None is an
unfilled buffer slot, not a black pixel fetched from the source bitmap.

<a id="pillow_wmf.halftone_scan.has_source"></a>

#### has\_source

```python
def has_source(bitmap, x, y, width, height)
```

Physical intersection, independent of filter output's closing cells.

<a id="pillow_wmf.dib_rle"></a>

# pillow\_wmf.dib\_rle

Bounded RLE4/RLE8 command decoding in bottom-up storage coordinates.

<a id="pillow_wmf.dib_rle.decode_rle"></a>

#### decode\_rle

```python
def decode_rle(data, width, height, depth, *, clip_spans=None)
```

Decode storage rows, optionally clipped during the native scan transfer.

``clip_spans(y)`` supplies disjoint half-open intervals in storage coordinates.
Encoded RLE4 runs restart at their high nibble after left clipping; absolute
runs retain their source phase. Clipping an already decoded bitmap differs.

<a id="pillow_wmf.dib_rle.truncate_rle"></a>

#### truncate\_rle

```python
def truncate_rle(data, depth, rows)
```

The commands of an RLE stream that fall in its first ``rows`` lines, ended there.

Native band transfers decode a compressed DIB's stream into the band's
own lines and stop once it leaves them.

<a id="pillow_wmf.binary"></a>

# pillow\_wmf.binary

Bounded little-endian IO and errors shared by graphics codecs.

<a id="pillow_wmf.binary.FormatError"></a>

## FormatError Objects

```python
class FormatError(ValueError)
```

The input cannot be interpreted safely as a graphics structure.

<a id="pillow_wmf.binary.ResourceLimitError"></a>

## ResourceLimitError Objects

```python
class ResourceLimitError(FormatError)
```

A configured safety limit was exceeded; never a recoverable omission.

<a id="pillow_wmf.mac_dbcs"></a>

# pillow\_wmf.mac\_dbcs

Windows Macintosh DBCS mappings, distinct from the similarly named ANSI pages.

<a id="pillow_wmf.placement"></a>

# pillow\_wmf.placement

The drawing area a metafile declares, used to size and fit an image.

<a id="pillow_wmf.placement.Placement"></a>

## Placement Objects

```python
@dataclass(frozen=True)
class Placement()
```

Bounds in units of ``units_per_inch``, and an optional default pixel size.

Without a default size, an image is sized from the bounds at 72 DPI.

<a id="pillow_wmf.gradient"></a>

# pillow\_wmf.gradient

Native GradientFill triangle rasterization in 48-bit fixed point.

Colours are 16-bit channels clamped to 0xff00. Each channel's plane is held
as a 64-bit value with 48 fractional bits: its per-pixel and per-row steps
are the plane's slopes divided by the triangle's doubled area and floored,
and its value at the top vertex carries a half-unit rounding bias. Rows run
from the top vertex to the row before the bottom one. Each edge is walked
with an integer error term; a row starts at the smallest x any edge reaches
on it, with that edge's colour, and ends before the largest. A horizontal
edge instead starts its row at its left vertex with the vertex's exact
colour, without the bias. Pixels step one x at a time and keep each
channel's top 8 bits.

<a id="pillow_wmf.gradient.triangle_spans"></a>

#### triangle\_spans

```python
def triangle_spans(corners, top_limit, bottom_limit)
```

Yield (y, left, right, colours) rows, colours a function of x giving (r, g, b).

<a id="pillow_wmf.gradient.mesh_triangles"></a>

#### mesh\_triangles

```python
def mesh_triangles(vertices, meshes, clip)
```

Yield each triangle's vertices in native drawing order.

Meshes whose vertices span less than 0x4000 pixels each way draw in
order. Larger ones are processed as a stack, last triangle first:
triangles outside the clip bounds are dropped, and any edge longer than
0x4000 on either axis splits the triangle at the midpoint of its longest
edge, by single-precision arithmetic, the half on the second vertex's
side drawn first. The stack and the added vertices have fixed capacity;
drawing stops when either runs out. Drawing clamps the vertices' colours
to 0xff00 in place, so later midpoints see the clamped values.

<a id="pillow_wmf.blit"></a>

# pillow\_wmf.blit

Integer source-transfer geometry and scan selection.

<a id="pillow_wmf.blit.BlitAxis"></a>

## BlitAxis Objects

```python
@dataclass(frozen=True)
class BlitAxis()
```

<a id="pillow_wmf.blit.BlitAxis.visible"></a>

#### visible

```python
def visible(source_limit: int, destination_limit: int) -> tuple[int, int]
```

Destination interval with in-bounds single samples, for a unit step in either direction.

<a id="pillow_wmf.blit.StretchAxis"></a>

## StretchAxis Objects

```python
@dataclass(frozen=True)
class StretchAxis()
```

<a id="pillow_wmf.blit.StretchAxis.samples"></a>

#### samples

```python
def samples(coordinate, mode)
```

Centre-phase DDA; reduction modes accumulate through each chosen scan.

<a id="pillow_wmf.dbcs_tables"></a>

# pillow\_wmf.dbcs\_tables

Windows NLS additions to Python's DBCS codecs.

These are encoding mappings, not font substitutions. User-defined character
areas retain their private-use code points even without a matching EUDC font.
Rows are traversed in lead-byte, then trail-byte order. GBK hole-range endpoints
below are inclusive.

<a id="pillow_wmf.execution"></a>

# pillow\_wmf.execution

Shared staged execution, handle ownership and backend save-stack bookkeeping.

<a id="pillow_wmf.execution.ExecutionContext"></a>

## ExecutionContext Objects

```python
class ExecutionContext()
```

Own one typed save stack; diagnostic call retention is optional.

<a id="pillow_wmf.ellipse"></a>

# pillow\_wmf.ellipse

Construct the exclusive-bound ellipse as a fixed-point device path.

<a id="pillow_wmf.ellipse.inside_frame_bounds"></a>

#### inside\_frame\_bounds

```python
def inside_frame_bounds(logical_bounds, device_bounds, width, scale)
```

Return full coverage and the 28.4 centreline for an inside-frame pen.

Logical equality retains a degenerate centreline, even when quantized
device bounds invert. Half-width rounding keeps the native asymmetry.

<a id="pillow_wmf.ellipse.box_corners"></a>

#### box\_corners

```python
def box_corners(bounds)
```

Native box traversal: retain the upper edge, reflect about its centre.

<a id="pillow_wmf.ellipse.box_axes"></a>

#### box\_axes

```python
def box_axes(bounds)
```

Quantize the box's half-edge vectors before angular/corner scaling.

<a id="pillow_wmf.ellipse.advanced_box_axes"></a>

#### advanced\_box\_axes

```python
def advanced_box_axes(bounds)
```

Centre and half-axis vectors of a GM_ADVANCED box, as its ellipse uses them.

<a id="pillow_wmf.ellipse.box_parallelogram"></a>

#### box\_parallelogram

```python
def box_parallelogram(bounds)
```

The (left-top, right-top, right-bottom, left-bottom) corners of an oriented box.

<a id="pillow_wmf.ellipse.corner_axes"></a>

#### corner\_axes

```python
def corner_axes(corners)
```

Centre, horizontal and north half-axis vectors of a transformed box.

The four 28.4 corners are mapped separately, so they need not form an
exact parallelogram; each quantity uses the corners native GDI does.

<a id="pillow_wmf.ellipse.ellipse_cubics"></a>

#### ellipse\_cubics

```python
def ellipse_cubics(
        left: int,
        top: int,
        right: int,
        bottom: int,
        *,
        null_pen=False,
        drawing_bounds=None,
        clockwise=False) -> tuple[tuple[Point, Point, Point, Point], ...]
```

Four GDI-style cubics, with orientation applied before quantization.

<a id="pillow_wmf.ellipse.advanced_ellipse_cubics"></a>

#### advanced\_ellipse\_cubics

```python
def advanced_ellipse_cubics(
        left: int, top: int, right: int,
        bottom: int) -> tuple[tuple[Point, Point, Point, Point], ...]
```

GM_ADVANCED ellipse cubics from a transformed, lower-right-inclusive 28.4 box.

Edges keep their world orientation, so a mirrored transform gives
``right < left``. See ``corner_ellipse_cubics``.

<a id="pillow_wmf.ellipse.corner_ellipse_cubics"></a>

#### corner\_ellipse\_cubics

```python
def corner_ellipse_cubics(
        corners) -> tuple[tuple[Point, Point, Point, Point], ...]
```

GM_ADVANCED ellipse cubics from the four transformed corners of its box.

The upper half starts at the right edge's midpoint. Control insets are
GDI's circle constant times half an edge: half the top edge rounded up
with its inset rounded down, half the left edge rounded down with its
inset rounded up, per device component. The lower half reflects the
upper through the sum of the right-top and left-bottom corners, so odd
spans place opposite points a sixteenth apart. For an axis-aligned even
integer box this is the compatible-mode construction.

<a id="pillow_wmf.ellipse.round_rect_figure"></a>

#### round\_rect\_figure

```python
def round_rect_figure(left,
                      top,
                      right,
                      bottom,
                      ellipse_width,
                      ellipse_height,
                      *,
                      null_pen=False,
                      drawing_bounds=None,
                      clockwise=False,
                      advanced=False,
                      corners=None) -> DevicePath
```

Place canonical ellipse quarters at four centres and connect the edges.

``advanced`` reflects the upper half through the exact centre of the
inclusive GM_ADVANCED box, as its ellipse does. ``corners`` gives the
transformed box of a rotating or shearing transform instead.

<a id="pillow_wmf.ellipse.corner_round_rect_figure"></a>

#### corner\_round\_rect\_figure

```python
def corner_round_rect_figure(corners, ellipse_width, ellipse_height, width,
                             height) -> DevicePath
```

A GM_ADVANCED rounded rectangle on the four transformed corners of its box.

Corner radii are the logical proportions of half the top edge and half
the right edge, each rounded up and then scaled to the nearest 28.4
unit. Controls round each device component by the sign of its axis, as
the axis-aligned construction does, and the lower half reflects the
upper through the sum of the right-top and left-bottom corners.

<a id="pillow_wmf.ellipse.ellipse_path"></a>

#### ellipse\_path

```python
def ellipse_path(left: int, top: int, right: int, bottom: int) -> Polygon
```

Flatten the four GDI-style cubic arcs of an exclusive-bound ellipse.

<a id="pillow_wmf.ellipse.arc_cubics"></a>

#### arc\_cubics

```python
def arc_cubics(left: int,
               top: int,
               right: int,
               bottom: int,
               start: tuple[int, int],
               end: tuple[int, int],
               *,
               null_pen=False,
               drawing_bounds=None,
               radial_bounds=None,
               clockwise=False,
               advanced=False,
               corners=None,
               angles=None) -> tuple[tuple[Point, Point, Point, Point], ...]
```

Cut an exclusive-bound ellipse at two radial directions.

Normalize radials in the inclusive device box, then construct cubics in
the exclusive-bound drawing box. WMF stores points on the radials, not
points required to lie on the ellipse. ``advanced`` takes the
GM_ADVANCED ellipse from the inclusive 28.4 ``drawing_bounds``, or from
the transformed box ``corners`` under a rotating or shearing transform.
``angles`` gives the two directions in degrees instead, as AngleArc
does; each then lies in the quadrant of its angle's floor.

<a id="pillow_wmf.ellipse.arc_figure"></a>

#### arc\_figure

```python
def arc_figure(left: int,
               top: int,
               right: int,
               bottom: int,
               start: Point,
               end: Point,
               *,
               closure: Literal["open", "chord", "pie"] = "open",
               null_pen=False,
               drawing_bounds=None,
               radial_bounds=None,
               clockwise=False,
               advanced=False,
               corners=None,
               angles=None) -> DevicePath
```

Retain one arc figure, optionally closed directly or through its centre.

<a id="pillow_wmf.ellipse.advanced_arc"></a>

#### advanced\_arc

```python
def advanced_arc(mapping,
                 box,
                 start,
                 end,
                 *,
                 direction=1,
                 closure="open",
                 null_pen=False,
                 angles=None,
                 inside_frame=0,
                 radial_box=None)
```

A GM_ADVANCED arc figure in world orientation, from a logical box.

A clockwise arc is the y-mirror image of a counterclockwise one, as a
mirroring transform gives. ``angles`` gives the arc's directions in
degrees in place of the radial points. ``inside_frame`` is the width of
a wide inside-frame pen, which insets the box at its corners; a box
narrower than the pen gives None, as the native call then does nothing.
``radial_box`` normalizes the radials when it differs from the drawn box.

<a id="pillow_wmf.bitmap_font"></a>

# pillow\_wmf.bitmap\_font

Windows raster fonts: strike selection, integer scaling and simulated styles.

A raster face is the set of FNT strikes sharing one family, weight, slant and
charset. GDI realizes it as follows:

* **Strike and scale.** Each strike offers its cell at every whole multiple
  up to eight. A positive height compares cells with the request (in device
  pixels); a negative height compares character heights (cell less internal
  leading). The mapper takes the least cost: the pixels an offer falls short,
  or four plus the pixels it overshoots, plus a penalty for a multiple past
  five, then the smaller multiple, then the smaller strike. The default
  (zero) height is a 16 pixel device cell, whatever the mapping. At
  PROOF_QUALITY only the strikes themselves are offered, unscaled in either
  direction; other qualities scale.
* **Width.** The vertical factor also scales glyphs horizontally, up to five
  times, unless a width is requested: then the horizontal factor is that
  width over the strike's average width, rounded half up, from one to five.
  Native choices bound the penalties for multiples of six, seven and eight
  (``UNEVEN_PENALTIES``); a choice they leave open is refused, as is a
  multiple past five with a requested width. Scaling replicates each pixel.
* **Resolution.** Strikes of one square resolution are chosen alike whatever
  it is. GDI weighs a strike digitized for non-square pixels by the aspect it
  realizes (its horizontal factor is the vertical one times its vertical
  over horizontal resolution, rounded down), and the strikes of faces mixing
  resolutions; neither choice is modelled, so such faces are refused, as are
  two strikes of one cell height.
* **Bold.** A weight more than 150 above the face's ORs each glyph with a
  copy one device pixel to the right and widens every advance by one pixel.
* **Italic.** Device row ``y`` of a cell ``h`` pixels high shifts right by
  ``(h - 1) // 2 - y // 2``; advances are unchanged. Bold italic glyphs of a
  scaled strike shift one pixel further. Emboldening a slanted row stops at
  the last byte the row covers, so the pixel bold adds past a glyph is lost
  where it starts a byte.
* **Background.** An opaque run spans its advances, or the furthest advance
  cell plus the italic overhang ``(h - 1) // 2`` if that reaches further,
  plus one pixel for bold. Spaced runs round their 16.16 end up.
* **Decorations.** Rules are a twelfth of the strike's cell thick, at least
  one pixel, and scale with the strike. The underline starts half its
  thickness plus one row below the baseline, no lower than the cell's last
  row; the strikeout starts a third of the character height above it,
  rounded up. Italic shifts the strikeout right by half its unscaled
  distance above the baseline.
* **Advances.** A run advances by whole device pixels, whatever the
  mapping; GDI reports extents as those positions converted to logical units.
  Character extra and justification, scaled to device units, accumulate in
  16.16 fixed point (each break's share truncated) and each glyph starts at
  its position rounded half up. Character extra that would leave an advance
  at zero or below is not added to it.
* **Orientation.** Escapement and orientation do not rotate raster text. A
  GM_ADVANCED scale changes the realized height without stretching glyphs; a
  quarter turn, with any scale, lays the run out upright (aligned, spaced or
  updating the current position alike) and turns it about its reference
  point (``transformed_run``); any other transform realizes an outline
  substitute. A reflected GM_COMPATIBLE page draws the run upright. A centred
  odd-width run puts its extra pixel before the reference point, except on a
  horizontally reflected page or turned to read down the device.
* **Metafiles.** A text record's font transform does not change the
  realization.

Byte codes are glyph codes: text reaches them through the font's charset
code page, glyph indices name them directly, and codes outside the font draw
its default character. Control characters are drawn with a system fallback
face, which also moves the run's other glyphs under a fractional scale, so
they are refused, as are paired (ETO_PDY) advances under a quarter turn.
Windows loads no font from version 1.0 or colour version
3.0 resources; ABC-spaced version 3.0 fonts load natively but are refused
here.

<a id="pillow_wmf.bitmap_font.BitmapFontFace"></a>

## BitmapFontFace Objects

```python
class BitmapFontFace()
```

The strikes of one raster face; a ``FontCollection`` face like ``FontFace``.

<a id="pillow_wmf.bitmap_font.BitmapFontFace.from_bytes"></a>

#### from\_bytes

```python
@classmethod
def from_bytes(cls, data)
```

Every raster and vector face of a ``.fon`` module or ``.fnt`` file, in resource order.

<a id="pillow_wmf.bitmap_font.BitmapFontFace.select"></a>

#### select

```python
def select(height, *, width=False, scaling=True)
```

The strike and vertical factor for a nonzero device-pixel height.

Every strike offers its cell at factors one to eight. The mapper takes
the least shortfall, or overshoot plus ``OVERSHOOT``, plus past five
the penalty for a width that stops scaling; ties go to the smaller
factor, then the smaller strike. A choice the bounded penalties leave
open is refused, as is a factor past five with a requested ``width``.
Without ``scaling`` (PROOF_QUALITY) only whole strikes are offered.

<a id="pillow_wmf.bitmap_font.BitmapFontFace.realize"></a>

#### realize

```python
def realize(request,
            scale,
            *,
            missing_glyph="notdef",
            advanced=False,
            aspect=1,
            codepage=None)
```

Realize for a device scale; ``codepage`` decodes the font's bytes (its charset's).

<a id="pillow_wmf.bitmap_font.font_decorations"></a>

#### font\_decorations

```python
def font_decorations(font)
```

A strike's rule thickness and underline and strikeout offsets above the baseline, unscaled.

Rules are a twelfth of the cell thick, at least one pixel. The underline
starts half its thickness plus one row below the baseline, but no lower
than the cell's last row; the strikeout starts a third of the character
height (cell less internal leading) above it, rounded up.

<a id="pillow_wmf.bitmap_font.BitmapRaster"></a>

## BitmapRaster Objects

```python
@dataclass
class BitmapRaster()
```

A realized raster strike, drawn like ``RasterFont`` but without FreeType.

``cmap`` maps characters to one-based positions in the strike's code
range; zero is the default character.

<a id="pillow_wmf.bitmap_font.BitmapRaster.italic_overhang"></a>

#### italic\_overhang

```python
@property
def italic_overhang()
```

Half the cell height less one, for simulated italic.

<a id="pillow_wmf.bitmap_font.BitmapRaster.overhang"></a>

#### overhang

```python
@property
def overhang()
```

TEXTMETRIC's overhang: the italic overhang, plus one pixel for bold.

<a id="pillow_wmf.bitmap_font.BitmapRaster.background_overhang"></a>

#### background\_overhang

```python
@property
def background_overhang()
```

How far an opaque run reaches past its advance cells, and past its end.

The italic overhang extends each advance cell; bold's pixel extends
the whole run, character extra included.

<a id="pillow_wmf.bitmap_font.BitmapRaster.glyph_index"></a>

#### glyph\_index

```python
def glyph_index(index, max_pixels)
```

A raster glyph index is a byte code; one outside the font draws its default character.

<a id="pillow_wmf.bitmap_font.quarter_turns"></a>

#### quarter\_turns

```python
def quarter_turns(m11, m12, m21, m22)
```

The quarter turns a GM_ADVANCED world-to-device transform rotates raster text by.

``None`` means GDI realizes an outline substitute instead: under a
reflection, a shear or any other angle.

<a id="pillow_wmf.bitmap_font.transformed_run"></a>

#### transformed\_run

```python
def transformed_run(layout, bold, turns, x, y)
```

Turn an upright raster run about its device reference point (x, y).

Glyph pixels turn as unit squares. The opaque cell spans the advances and
the italic overhang, not bold's extra pixel, and takes one more pixel at
the device end of the run axis. A rule turned upside down along the
cross axis moves one pixel along it. With no turn this is a reflected
page mapping, which draws the run upright.

<a id="pillow_wmf.halftone_power"></a>

# pillow\_wmf.halftone\_power

Six-decimal GDI tent-weight powers, using reproducible logarithm samples.

The native packed tables encode rounded log10 samples at 0.001 intervals on
[1, 10]. Generate those mathematical values, not copies of proprietary tables.
Only table construction uses Decimal; interpolation and powers use integers.

<a id="pillow_wmf.halftone_power.round_ratio"></a>

#### round\_ratio

```python
def round_ratio(numerator, denominator)
```

Round a signed ratio to nearest, with ties away from zero.

<a id="pillow_wmf.halftone_power.tent_power"></a>

#### tent\_power

```python
def tent_power(value)
```

Native asymmetric power curve; the exact half-weight bypasses power.

<a id="pillow_wmf.bitmap"></a>

# pillow\_wmf.bitmap

Packed DIB codecs, separate from WMF record framing and brush sampling.

<a id="pillow_wmf.bitmap.RGBBitmap"></a>

## RGBBitmap Objects

```python
@dataclass(frozen=True)
class RGBBitmap()
```

Immutable, top-down RGB pixels; storage orientation is a codec concern.

<a id="pillow_wmf.bitmap.RGBBitmap.monochrome"></a>

#### monochrome

```python
def monochrome(background: tuple[int, int,
                                 int] = (255, 255, 255)) -> "RGBBitmap"
```

Realize RGB-to-mono colour-key conversion, not a brightness filter.

<a id="pillow_wmf.bitmap.encode_dib24"></a>

#### encode\_dib24

```python
def encode_dib24(bitmap: RGBBitmap, *, top_down: bool = False) -> BitmapData
```

Build a 40-byte BITMAPINFOHEADER and DWORD-aligned BGR scanlines.

<a id="pillow_wmf.bitmap.encode_dib"></a>

#### encode\_dib

```python
def encode_dib(width,
               height,
               samples,
               *,
               depth,
               colors=(),
               masks=None,
               header_size=40,
               top_down=False,
               rle=False,
               color_usage=0)
```

Record exact integer pixels, without quantization or palette selection.

Indexed samples are table indexes; direct-colour samples are packed words
in the requested RGB/mask layout. Samples are supplied top-to-bottom.
For DIB_PAL_COLORS, colors contains WORD logical-palette indexes instead
of RGB triples. DIB_PAL_INDICES has no table.

<a id="pillow_wmf.bitmap.DIBLayout"></a>

## DIBLayout Objects

```python
@dataclass(frozen=True)
class DIBLayout()
```

Validated packed layout, before choosing full-image or scan-band decoding.

<a id="pillow_wmf.bitmap.DIBLayout.complete"></a>

#### complete

```python
@property
def complete() -> bool
```

Whether the packed object contains the entire declared image.

<a id="pillow_wmf.bitmap.DIBLayout.decode"></a>

#### decode

```python
def decode(rows: int | None = None,
           *,
           replicate_channels=True,
           preserve_gaps=False,
           palette=None,
           clip_spans=None,
           gap_color=None) -> RGBBitmap
```

Decode rows from the beginning of the pixel buffer, not a row offset.

For direct RLE scans, ``clip_spans`` provides top-down clip intervals.
``gap_color`` selects a realized background instead of palette index 0;
``preserve_gaps`` retains coverage so unwritten pixels can be skipped.

<a id="pillow_wmf.bitmap.DIBLayout.index"></a>

#### index

```python
def index(x, y, *, rows=None)
```

Read an uncompressed indexed sample in top-down coordinates.

<a id="pillow_wmf.bitmap.read_dib"></a>

#### read\_dib

```python
def read_dib(bitmap: BitmapData,
             *,
             color_usage: int = 0,
             max_pixels: int = DEFAULT_MAX_BITMAP_PIXELS) -> DIBLayout
```

Validate the supported packed DIB layout without allocating pixels.

Core, Info, V2, V3, OS/2 2.x, V4 and V5 headers; RGB tables, direct RGB,
bitfields and RLE4/RLE8. JPEG, PNG, alpha bit fields, CMYK and 2- or
64-bit layouts parse, but transfers do not draw them, as natively.
Logical-palette references remain unresolved until decoding.
The decoder checks the required pixel extent; bands may omit other rows.

<a id="pillow_wmf.bitmap.decode_dib"></a>

#### decode\_dib

```python
def decode_dib(bitmap: BitmapData,
               *,
               color_usage: int = 0,
               max_pixels: int = DEFAULT_MAX_BITMAP_PIXELS,
               palette=None) -> RGBBitmap
```

Decode a complete packed DIB into immutable top-down RGB pixels.

<a id="pillow_wmf.mapping"></a>

# pillow\_wmf.mapping

Logical-to-device coordinate state; the default device is the Windows reference bitmap.

<a id="pillow_wmf.mapping.fixed"></a>

#### fixed

```python
def fixed(value: float) -> int
```

Convert to signed 28.4; exact half-unit ties go away from zero.

<a id="pillow_wmf.mapping.ReferenceDevice"></a>

## ReferenceDevice Objects

```python
@dataclass(frozen=True)
class ReferenceDevice()
```

Device capabilities behind the physical mapping modes.

These describe the device a DC belongs to, not the canvas being drawn.
The default is the Windows reference bitmap device, the only profile
with native references; others follow the same arithmetic unverified.

Without a ``dpi``, physical window extents derive from the millimetre
size instead, as native EMF playback does for the metafile's reference
device.

<a id="pillow_wmf.mapping.ReferenceDevice.extents"></a>

#### extents

```python
def extents(mode: int) -> tuple[tuple[int, int], tuple[int, int]]
```

Window and viewport extents selected by a physical mapping mode.

<a id="pillow_wmf.mapping.Mapping"></a>

## Mapping Objects

```python
@dataclass
class Mapping()
```

<a id="pillow_wmf.mapping.Mapping.rotated"></a>

#### rotated

```python
@property
def rotated() -> bool
```

Whether the world transform mixes the axes (rotates or shears).

<a id="pillow_wmf.mapping.Mapping.device_world"></a>

#### device\_world

```python
@property
def device_world() -> tuple
```

The world transform followed by the page mapping, as one float32 matrix.

GDI composes the two before mapping; with an identity page this is
the world transform itself.

<a id="pillow_wmf.mapping.Mapping.uniform_rotation"></a>

#### uniform\_rotation

```python
@property
def uniform_rotation() -> bool
```

Whether the world transform keeps circles round: orthogonal axes of equal length.

<a id="pillow_wmf.mapping.Mapping.rotated_pen_scale"></a>

#### rotated\_pen\_scale

```python
def rotated_pen_scale(width: int) -> tuple[Fraction, Fraction]
```

Device scales realizing a pen of ``width`` under a uniform rotation.

Each device axis takes the logical width vector along that axis,
rounds both components to 28.4 and truncates its length, so a pen
narrows slightly at oblique angles.

<a id="pillow_wmf.mapping.Mapping.linear_scale"></a>

#### linear\_scale

```python
@property
def linear_scale()
```

Signed linear transform for pen support and logical directions.

Point mapping separately preserves native product/translation rounding.
Under a rotating or shearing transform these are the lengths of the
transformed unit vectors, which a rotation preserves.

<a id="pillow_wmf.mapping.Mapping.translation_only"></a>

#### translation\_only

```python
@property
def translation_only() -> bool
```

Whether the realized FLOAT transform leaves both axes unchanged.

<a id="pillow_wmf.mapping.Mapping.clip_point"></a>

#### clip\_point

```python
def clip_point(x: int, y: int) -> tuple[int, int]
```

Rectangular clip edges use the driver's fixed-point transform.

<a id="pillow_wmf.mapping.Mapping.edge_point"></a>

#### edge\_point

```python
def edge_point(x: int, y: int) -> tuple[int, int]
```

Map half-open device edges, rather than inclusive pixel centres.

<a id="pillow_wmf.mapping.Mapping.device_point"></a>

#### device\_point

```python
def device_point(x: int, y: int) -> tuple[int, int]
```

Driver coordinates: quantize translation and product to 28.4.

The translation is realized separately, not reassociated with the
logical coordinate as (value - window_origin) * scale. Both stages
precede pixel rounding, which matters near half-pixel boundaries.
Driver scale coefficients and products are single precision before
fixed-point conversion; retaining Python doubles can miss a tie.
``point`` retains the separate LPtoDP-style integer conversion.

<a id="pillow_wmf.mapping.Mapping.fixed_point"></a>

#### fixed\_point

```python
def fixed_point(x, y)
```

Map a point without discarding its device-space sixteenths.

Under a rotating or shearing transform each coordinate is the float32
sum of its two float32 products, converted to 28.4, plus the 28.4
translation.

<a id="pillow_wmf.mapping.Mapping.inside_frame_corners"></a>

#### inside\_frame\_corners

```python
def inside_frame_corners(lt, rt, lb, width)
```

Inset a box's 28.4 corners for an inside-frame pen, as native EBOX does.

The vectors (-width, width) and (width, width) are mapped through the
linear world-to-device transform to 28.4 and halved, rounding up; the
upper-right corner moves by the first, the upper-left by the second and
the lower-left back by the first.

<a id="pillow_wmf.mapping.Mapping.rotated_logical_point"></a>

#### rotated\_logical\_point

```python
def rotated_logical_point(x, y) -> tuple[int, int]
```

The nearest logical point to a 28.4 device point under a rotating transform.

<a id="pillow_wmf.mapping.Mapping.logical_from_fixed"></a>

#### logical\_from\_fixed

```python
def logical_from_fixed(x: int, y: int) -> tuple[float, float]
```

The exact logical point a 28.4 device point maps back to.

<a id="pillow_wmf.mapping.Mapping.logical_point"></a>

#### logical\_point

```python
def logical_point(x, y) -> tuple[int, int]
```

DPtoLP: the nearest logical point to a device point.

<a id="pillow_wmf.mapping.Mapping.clip_displacement"></a>

#### clip\_displacement

```python
def clip_displacement(x: int, y: int) -> tuple[int, int]
```

OffsetClipRgn rounds transformed distances symmetrically at ties.

<a id="pillow_wmf.mapping.Mapping.advance_logical_position"></a>

#### advance\_logical\_position

```python
def advance_logical_position(logical_origin, device_origin, device_position)
```

Map a text-layout displacement back to the logical current position.

Retain the fractional logical start. Native current-position updates
floor the displaced device coordinate before inverse mapping.

<a id="pillow_wmf.mapping.Mapping.scale_extent"></a>

#### scale\_extent

```python
def scale_extent(*, window: bool, xn: int, xd: int, yn: int, yd: int) -> None
```

ScaleWindowExtEx and ScaleViewportExtEx, in GDI's 32-bit integers.

Each product wraps to 32 bits and divides truncating toward zero; a
zero divisor, a zero result or the one overflowing quotient fails.

<a id="pillow_wmf.mapping.Mapping.isotropic_viewport"></a>

#### isotropic\_viewport

```python
def isotropic_viewport() -> tuple[int, int]
```

The viewport extent with the window's physical aspect ratio.

The shrunk axis can round to zero; callers decide how to treat that.

<a id="pillow_wmf.gdi"></a>

# pillow\_wmf.gdi

GDI command interface used by recorders, trace sinks and future raster devices.

The interface retains primitive identity and logical coordinates. It does not
claim to implement rasterization or the complete Windows device-context state.

<a id="pillow_wmf.gdi.UnsupportedOperation"></a>

## UnsupportedOperation Objects

```python
class UnsupportedOperation(NotImplementedError)
```

A backend does not implement this operation.

<a id="pillow_wmf.gdi.InvalidOperation"></a>

## InvalidOperation Objects

```python
class InvalidOperation(ValueError)
```

Invalid call data rejected before the backend changes drawing state.

<a id="pillow_wmf.gdi.PreparedCall"></a>

## PreparedCall Objects

```python
@dataclass(frozen=True)
class PreparedCall()
```

Opaque, single-use preparation tied to one context revision.

Callers must not construct or modify these tokens. Preparation may warm
caches but does not publish handles, append commands or draw pixels.
Backends flag predicted null creations and recorders flag operations whose
playback semantics differ, so a recording pair can reject them in advance.

<a id="pillow_wmf.gdi.GDI"></a>

## GDI Objects

```python
class GDI()
```

Override invoke to implement a backend. Arguments are immutable values.

<a id="pillow_wmf.gdi.GDI.is_null_object"></a>

#### is\_null\_object

```python
def is_null_object(handle: Handle) -> bool
```

Whether a creation produced a native null object rather than a resource.

Logical handles still represent failed creations for subsequent calls;
emulating backends may share a typed null handle across failures.
WMF playback uses this result to preserve native file-slot allocation.
Non-emulating backends may retain the default successful-creation model.

<a id="pillow_wmf.gdi.GDI.prepare"></a>

#### prepare

```python
def prepare(call: Call) -> PreparedCall
```

Validate without drawing; backends must opt into staged execution.

<a id="pillow_wmf.gdi.GDI.apply"></a>

#### apply

```python
def apply(prepared: PreparedCall) -> Handle | int | None
```

Apply an unchanged preparation; execution failures are fatal.

<a id="pillow_wmf.gdi.GDI.set_brush_origin"></a>

#### set\_brush\_origin

```python
def set_brush_origin(x: int, y: int) -> None
```

Align pattern and hatch brushes to device point (x, y).

<a id="pillow_wmf.gdi.GDI.set_arc_direction"></a>

#### set\_arc\_direction

```python
def set_arc_direction(direction: int) -> None
```

AD_COUNTERCLOCKWISE (1) or AD_CLOCKWISE (2) for arcs, chords and pies.

<a id="pillow_wmf.gdi.GDI.arc_to"></a>

#### arc\_to

```python
def arc_to(left: int, top: int, right: int, bottom: int, start_x: int,
           start_y: int, end_x: int, end_y: int) -> None
```

A line from the current position to the arc's start, then the arc; the position moves to its end.

<a id="pillow_wmf.gdi.GDI.angle_arc"></a>

#### angle\_arc

```python
def angle_arc(x: int, y: int, radius: int, start: float, sweep: float) -> None
```

A line from the current position, then a circular arc by angle in degrees.

<a id="pillow_wmf.gdi.GDI.begin_path"></a>

#### begin\_path

```python
def begin_path() -> None
```

Record subsequent drawing into the DC path instead of painting it.

<a id="pillow_wmf.gdi.GDI.select_clip_path"></a>

#### select\_clip\_path

```python
def select_clip_path(mode: int) -> None
```

Combine the clip with the path's interior: RGN_AND, OR, XOR, DIFF or COPY (1-5).

<a id="pillow_wmf.gdi.GDI.gradient_fill"></a>

#### gradient\_fill

```python
def gradient_fill(mode: int, vertices, meshes) -> None
```

GradientFill: TRIVERTEX ``(x, y, red, green, blue, alpha)`` tuples with
16-bit channels, and index pairs (rectangle modes 0 and 1) or triples
(triangle mode 2).

<a id="pillow_wmf.gdi.GDI.set_color_adjustment"></a>

#### set\_color\_adjustment

```python
def set_color_adjustment(flags: int = 0,
                         illuminant: int = 0,
                         red_gamma: int = 10000,
                         green_gamma: int = 10000,
                         blue_gamma: int = 10000,
                         black: int = 0,
                         white: int = 10000,
                         contrast: int = 0,
                         brightness: int = 0,
                         colorfulness: int = 0,
                         tint: int = 0) -> None
```

SetColorAdjustment: the COLORADJUSTMENT fields HALFTONE stretching applies.

<a id="pillow_wmf.gdi.GDI.set_miter_limit"></a>

#### set\_miter\_limit

```python
def set_miter_limit(limit: float) -> None
```

Limit miter joins of geometric pens to ``limit`` times the pen width.

<a id="pillow_wmf.gdi.GDI.modify_world_transform"></a>

#### modify\_world\_transform

```python
def modify_world_transform(m11: float, m12: float, m21: float, m22: float,
                           dx: float, dy: float, mode: int) -> None
```

Combine the GM_ADVANCED world transform with a matrix: MWT_IDENTITY,
MWT_LEFTMULTIPLY, MWT_RIGHTMULTIPLY or MWT_SET (1-4).

<a id="pillow_wmf.gdi.GDI.set_world_transform"></a>

#### set\_world\_transform

```python
def set_world_transform(m11: float, m12: float, m21: float, m22: float,
                        dx: float, dy: float) -> None
```

Replace the GM_ADVANCED world transform: x' = x*m11 + y*m21 + dx, y' = x*m12 + y*m22 + dy.

<a id="pillow_wmf.gdi.GDI.ext_select_clip_region"></a>

#### ext\_select\_clip\_region

```python
def ext_select_clip_region(region: Handle | None, mode: int) -> None
```

Combine the clip with a device-space region: RGN_AND, OR, XOR, DIFF or COPY (1-5).

<a id="pillow_wmf.gdi.GDI.get_clip_box"></a>

#### get\_clip\_box

```python
def get_clip_box() -> tuple[int, int, int, int] | None
```

The clip's bounding box in logical units; None when nothing is visible.

A query, not a call: backends that cannot answer raise
UnsupportedOperation.

<a id="pillow_wmf.gdi.GDI.set_meta_region"></a>

#### set\_meta\_region

```python
def set_meta_region() -> None
```

Make the current clip the meta region and reset the clip.

<a id="pillow_wmf.gdi.GDI.set_font_xform"></a>

#### set\_font\_xform

```python
def set_font_xform(x_scale: float | None, y_scale: float | None) -> None
```

Mark a GM_COMPATIBLE metafile text record, with the scales it was recorded with.

EMF playback sets these around such a record and clears them with
None. While set, text takes compatible-mode orientation, and nonzero
scales size its font in place of the page scale.

<a id="pillow_wmf.gdi.GDI.get_stock_object"></a>

#### get\_stock\_object

```python
def get_stock_object(index: int) -> Handle
```

A stock brush, pen, font or palette (GetStockObject index, 0-19).

<a id="pillow_wmf.gdi.GDI.ext_create_pen"></a>

#### ext\_create\_pen

```python
def ext_create_pen(style: int,
                   width: int,
                   color: int,
                   brush_style: int = 0,
                   hatch: int = 0,
                   entries: tuple[int, ...] = (),
                   bitmap: BitmapData | None = None) -> Handle
```

ExtCreatePen: type, style, end cap and join bits, with its LOGBRUSH and user style.

A DIB pattern pen carries its packed DIB; ``color`` is then its colour usage.

<a id="pillow_wmf.gdi.GDI.poly_bezier"></a>

#### poly\_bezier

```python
def poly_bezier(points: tuple[tuple[int, int], ...]) -> None
```

A start point and three points (two controls and an end) per cubic.

<a id="pillow_wmf.gdi.GDI.poly_bezier_to"></a>

#### poly\_bezier\_to

```python
def poly_bezier_to(points: tuple[tuple[int, int], ...]) -> None
```

Cubics from the current position, which moves to the last point.

<a id="pillow_wmf.gdi.GDI.poly_draw"></a>

#### poly\_draw

```python
def poly_draw(points: tuple[tuple[int, int], ...], types: bytes) -> None
```

Lines and cubics with one PT_* type per point, from the current position.

<a id="pillow_wmf.gdi.GDI.gdi_comment"></a>

#### gdi\_comment

```python
def gdi_comment(data: bytes) -> None
```

A metafile comment (GdiComment); it draws nothing.

<a id="pillow_wmf.gdi.GDI.set_dib_to_device"></a>

#### set\_dib\_to\_device

```python
def set_dib_to_device(x: int, y: int, width: int, height: int, src_x: int,
                      src_y: int, start_scan: int, scan_count: int,
                      color_usage: int, source: BitmapData) -> None
```

Transfer a band from a complete packed DIB using logical coordinates.

<a id="pillow_wmf.gdi.GDI.transparent_blt"></a>

#### transparent\_blt

```python
def transparent_blt(x: int, y: int, width: int, height: int, src_x: int,
                    src_y: int, src_width: int, src_height: int,
                    transparent: int, source: BitmapData) -> None
```

Stretch a packed DIB, leaving pixels of the ``transparent`` COLORREF untouched.

<a id="pillow_wmf.gdi.GDI.alpha_blend"></a>

#### alpha\_blend

```python
def alpha_blend(x: int, y: int, width: int, height: int, src_x: int,
                src_y: int, src_width: int, src_height: int, blend: int,
                source: BitmapData) -> None
```

AlphaBlend: ``blend`` packs BLENDFUNCTION (op, flags, constant alpha, AC_SRC_ALPHA).

<a id="pillow_wmf.gdi.GDI.plg_blt"></a>

#### plg\_blt

```python
def plg_blt(points: tuple[tuple[int, int], tuple[int, int], tuple[int, int]],
            src_x: int,
            src_y: int,
            src_width: int,
            src_height: int,
            source: BitmapData,
            mask: BitmapData | None = None,
            mask_x: int = 0,
            mask_y: int = 0,
            mask_usage: int = 0) -> None
```

PlgBlt: map the source rectangle onto the parallelogram whose upper-left,
upper-right and lower-left corners are ``points``. Where a 1-bpp ``mask`` is
given, only pixels whose mask bit is 1 are copied.

<a id="pillow_wmf.gdi.GDI.mask_blt"></a>

#### mask\_blt

```python
def mask_blt(x: int,
             y: int,
             width: int,
             height: int,
             src_x: int,
             src_y: int,
             rop: int,
             source: BitmapData | None,
             mask: BitmapData | None = None,
             mask_x: int = 0,
             mask_y: int = 0,
             mask_usage: int = 0,
             src_size: tuple[int, int] | None = None) -> None
```

MaskBlt: ROP4's foreground ROP3 where the 1-bpp mask is 1, background elsewhere.

``mask_usage`` 2 (DIB_PAL_INDICES) marks a mask without a colour table.
``src_size`` gives a source rectangle other than the destination size,
as when playback maps it through a scaled source DC; the mask covers
the source rectangle and stretches with it.

<a id="pillow_wmf.widen"></a>

# pillow\_wmf.widen

Geometric pen geometry: the pen perpendicular, square caps, miter limits
and mitred Rectangle frame outlines.

Paths and wide strokes are widened by ``widener``; this module holds the pen
vector arithmetic it shares and the frame outline mitred Rectangle frames use.

<a id="pillow_wmf.widen.PenShape"></a>

## PenShape Objects

```python
@dataclass(frozen=True)
class PenShape()
```

A realized geometric pen: its polygon, device half-widths, mapping scale and style.

<a id="pillow_wmf.widen.perpendicular"></a>

#### perpendicular

```python
def perpendicular(pen: PenGeometry, direction: Point) -> Point
```

The half-width vector on the left of ``direction``, as native widening computes it.

The record's first edge is the reverse of its last, so the signs of the
two edges' cross products with the direction differ, and a binary search
finds the draw vertex where the sign changes. The vector runs from half
the adjacent edge before that vertex along the edge with the smaller
cross product, by the share of the other cross product, divided with
rounding at the half. A record found from a negative first edge negates
the vector. Each component then snaps to a multiple of half a pixel,
x ties toward zero and y ties away from it.

<a id="pillow_wmf.widen.square_vector"></a>

#### square\_vector

```python
def square_vector(shape: PenShape, direction: Point) -> Point
```

Half-width extension along the line, for square caps.

The 28.4 direction is scaled, in single precision, by half the pen's
world width over the direction's length in whole world units, and each
component rounded half away from zero.

<a id="pillow_wmf.widen.outline"></a>

#### outline

```python
def outline(shape: PenShape,
            segments: tuple[StrokeSegment, ...],
            closed: bool,
            *,
            perps: list[Point] | None = None,
            seam: int = 0) -> list[Polygon]
```

Native widened outlines of one figure, for winding-rule filling.

``perps`` overrides each segment's left half-width vector, as a box
frame does by sharing one perpendicular between parallel edges. An open
figure with a ``seam`` joint starts its outline at that joint's left side.

