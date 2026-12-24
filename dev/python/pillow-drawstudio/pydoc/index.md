<a id="pillow_drawstudio"></a>

# pillow\_drawstudio

DrawStudio (Amiga) image plugin for Pillow.

Import this module to register the format with Pillow::

    import pillow_drawstudio
    from PIL import Image

    pillow_drawstudio.add_fonts("fonts")  # the drawings only name theirs
    with Image.open("drawing.dsdr") as image:
        image.load(dpi=150)

<a id="pillow_drawstudio.image"></a>

# pillow\_drawstudio.image

Pillow's entry point for DrawStudio drawings.

<a id="pillow_drawstudio.image.DrawStudioImageFile"></a>

## DrawStudioImageFile Objects

```python
class DrawStudioImageFile(ImageFile.ImageFile)
```

A drawing, with a frame for each page.

<a id="pillow_drawstudio.image.DrawStudioImageFile.load"></a>

#### load

```python
def load(*, size=None, dpi=None)
```

Draw the current page, at 72 DPI unless given a size in pixels or a DPI.

<a id="pillow_drawstudio.colours"></a>

# pillow\_drawstudio.colours

Works out the colours that fill a shape: patterns, gradients and bitmaps.

<a id="pillow_drawstudio.colours.gradient_colours"></a>

#### gradient\_colours

```python
def gradient_colours(gradient, count)
```

The colours along a gradient as RGBA, at the middle of each of a number of steps.

<a id="pillow_drawstudio.colours.draw_gradient"></a>

#### draw\_gradient

```python
def draw_gradient(gradient, size, box)
```

An RGBA picture of a gradient that fills a box, which is in the picture's pixels.

<a id="pillow_drawstudio.colours.draw_pattern"></a>

#### draw\_pattern

```python
def draw_pattern(pattern, size, scale, origin)
```

An RGBA picture of an 8x8 pattern, one point to a pixel, with its corner at the origin.

<a id="pillow_drawstudio.colours.repeat"></a>

#### repeat

```python
def repeat(tile, size, scale, origin)
```

Cover a picture with copies of a tile, at a number of pixels to each of the tile's.

<a id="pillow_drawstudio.colours.bitmap_image"></a>

#### bitmap\_image

```python
def bitmap_image(bitmap, see_through=False)
```

A bitmap as an RGBA picture.

<a id="pillow_drawstudio.encoding"></a>

# pillow\_drawstudio.encoding

The names that Type 1 fonts give to characters.

<a id="pillow_drawstudio.fonts"></a>

# pillow\_drawstudio.fonts

Finds the fonts that drawings name. They aren't in the files.

<a id="pillow_drawstudio.fonts.DEFAULT"></a>

#### DEFAULT

what DrawStudio uses when it hasn't got the right one

<a id="pillow_drawstudio.fonts.add_fonts"></a>

#### add\_fonts

```python
def add_fonts(path)
```

Add a Type 1 font (.pfb or .pfa), or a folder of them, for text to be drawn with.

Returns the names of the fonts that were added.

<a id="pillow_drawstudio.geometry"></a>

# pillow\_drawstudio.geometry

Turns curves and strokes into polygons, following PostScript's rules.

<a id="pillow_drawstudio.geometry.flatten_curve"></a>

#### flatten\_curve

```python
def flatten_curve(p0, p1, p2, p3, tolerance)
```

Points along a cubic after p0, straying no further than the tolerance.

<a id="pillow_drawstudio.geometry.split_dashes"></a>

#### split\_dashes

```python
def split_dashes(points, closed, pattern)
```

The runs of a line that a dash pattern leaves drawn.

<a id="pillow_drawstudio.geometry.stroke"></a>

#### stroke

```python
def stroke(points,
           closed,
           width,
           *,
           join="miter",
           round_caps=False,
           tolerance=1.0)
```

Polygons that together cover a stroked line. Joins are miter, bevel, round or butt.

<a id="pillow_drawstudio.document"></a>

# pillow\_drawstudio.document

Reads DrawStudio drawings into pages, layers and objects.

Lengths are in points from the top left of the page, with y going down.

<a id="pillow_drawstudio.document.FormatError"></a>

## FormatError Objects

```python
class FormatError(ValueError)
```

The file isn't a DrawStudio drawing, or it's damaged.

<a id="pillow_drawstudio.document.NotFinite"></a>

## NotFinite Objects

```python
class NotFinite(FormatError)
```

A number is infinite, or isn't a number.

<a id="pillow_drawstudio.document.Colour"></a>

## Colour Objects

```python
@dataclass
class Colour()
```

<a id="pillow_drawstudio.document.Colour.opacity"></a>

#### opacity

in percent

<a id="pillow_drawstudio.document.Pattern"></a>

## Pattern Objects

```python
@dataclass
class Pattern()
```

<a id="pillow_drawstudio.document.Pattern.rows"></a>

#### rows

8 of them, with the leftmost pixel in the highest bit

<a id="pillow_drawstudio.document.Gradient"></a>

## Gradient Objects

```python
@dataclass
class Gradient()
```

<a id="pillow_drawstudio.document.Gradient.centre"></a>

#### centre

how far it's moved, in percent

<a id="pillow_drawstudio.document.Text"></a>

## Text Objects

```python
@dataclass
class Text()
```

<a id="pillow_drawstudio.document.Text.size"></a>

#### size

across and down

<a id="pillow_drawstudio.document.Item"></a>

## Item Objects

```python
@dataclass
class Item()
```

An object in a drawing.

<a id="pillow_drawstudio.document.Item.start"></a>

#### start

names of the shapes at its ends

<a id="pillow_drawstudio.document.Item.size"></a>

#### size

radii, or a bitmap's width and height

<a id="pillow_drawstudio.document.Item.lost"></a>

#### lost

it has a number that isn't finite, so it can't be drawn

<a id="pillow_drawstudio.document.Layer"></a>

## Layer Objects

```python
@dataclass
class Layer()
```

<a id="pillow_drawstudio.document.Layer.items"></a>

#### items

the one on top is first

<a id="pillow_drawstudio.document.Page"></a>

## Page Objects

```python
@dataclass
class Page()
```

<a id="pillow_drawstudio.document.Page.layers"></a>

#### layers

the one on top is first

<a id="pillow_drawstudio.document.Document"></a>

## Document Objects

```python
@dataclass
class Document()
```

<a id="pillow_drawstudio.document.Document.parse"></a>

#### parse

```python
@classmethod
def parse(cls, data, tolerant=False)
```

Read a drawing. If tolerant, stop at any damage and keep what came before it.

<a id="pillow_drawstudio.render"></a>

# pillow\_drawstudio.render

Draws pages the way DrawStudio does.

This follows what DrawStudio Lite 2.0.0 exports in greyscale: even-odd fills with
the outline on top, and see-through colours mixed evenly with what's behind.

<a id="pillow_drawstudio.render.BAND_PIXELS"></a>

#### BAND\_PIXELS

supersampled pixels to hold at once

<a id="pillow_drawstudio.render.GREYED"></a>

#### GREYED

how strong colours are in a greyed layer

<a id="pillow_drawstudio.render.CURVE"></a>

#### CURVE

how long handles are for a quarter of a circle

<a id="pillow_drawstudio.render.MAX_DASHES"></a>

#### MAX\_DASHES

in one line: only a damaged file needs more

<a id="pillow_drawstudio.render.THINNEST_END"></a>

#### THINNEST\_END

ends don't get any smaller than they are for this width

<a id="pillow_drawstudio.render.Shape"></a>

## Shape Objects

```python
@dataclass
class Shape()
```

Polygons to paint: overlaps are holes if it's a fill, but not if it's an outline.

<a id="pillow_drawstudio.render.Picture"></a>

## Picture Objects

```python
@dataclass
class Picture()
```

An image to paint, and the matrix from its pixels to the page.

<a id="pillow_drawstudio.render.Picture.paint"></a>

#### paint

for a mask

<a id="pillow_drawstudio.render.Run"></a>

## Run Objects

```python
@dataclass
class Run()
```

One part of an object's outline, and how long its first and last segments are if they're straight.

<a id="pillow_drawstudio.render.paints"></a>

#### paints

```python
def paints(page, bitmaps, tolerance, thinnest=0.0)
```

Everything to paint for a page, in order.

<a id="pillow_drawstudio.render.missing_fonts"></a>

#### missing\_fonts

```python
def missing_fonts(page)
```

The names of fonts that the page's text needs, and that haven't been added.

<a id="pillow_drawstudio.render.render"></a>

#### render

```python
def render(page, bitmaps, size, scale)
```

Draw a page onto white paper, given its size in pixels and how many there are to a point.

<a id="pillow_drawstudio.render._Band"></a>

## \_Band Objects

```python
class _Band()
```

A strip of the page, at the size it's drawn at before being shrunk.

<a id="pillow_drawstudio.render._Band.visible"></a>

#### visible

```python
def visible(box)
```

The pixels in a box on the page, or None if they're elsewhere.

<a id="pillow_drawstudio.render._Band.paint"></a>

#### paint

```python
def paint(mask, area, job)
```

Put a paint onto the canvas through a mask.

<a id="pillow_drawstudio.type1"></a>

# pillow\_drawstudio.type1

Reads the letters out of Adobe Type 1 fonts, which DrawStudio uses for all its text.

<a id="pillow_drawstudio.type1.FontError"></a>

## FontError Objects

```python
class FontError(ValueError)
```

This isn't a Type 1 font, or it's damaged.

<a id="pillow_drawstudio.type1.Font"></a>

## Font Objects

```python
class Font()
```

A Type 1 font, as a .pfb or .pfa file.

<a id="pillow_drawstudio.type1.Font.glyph"></a>

#### glyph

```python
def glyph(char)
```

The outline for a character, or None if the font hasn't got it.

