<a id="pillow_prodraw"></a>

# pillow\_prodraw

Professional Draw (Amiga) image plugin for Pillow.

Import this module to register the format with Pillow::

    import pillow_prodraw
    from PIL import Image

    with Image.open("drawing.clips") as image:
        image.load(size=(640, 480))

<a id="pillow_prodraw.image"></a>

# pillow\_prodraw.image

Pillow's entry point for Professional Draw files.

<a id="pillow_prodraw.image.FONT_UNITS_PER_INCH"></a>

#### FONT\_UNITS\_PER\_INCH

draws characters at 72 point

<a id="pillow_prodraw.image.ProDrawImageFile"></a>

## ProDrawImageFile Objects

```python
class ProDrawImageFile(ImageFile.ImageFile)
```

A clip file, font or document, with a frame for each clip, character or page.

<a id="pillow_prodraw.image.ProDrawImageFile.load"></a>

#### load

```python
def load(*, size=None, dpi=None)
```

Draw the current frame, at 72 DPI unless given a size in pixels or a DPI.

<a id="pillow_prodraw.geometry"></a>

# pillow\_prodraw.geometry

Turns curves and strokes into polygons, following PostScript's rules.

<a id="pillow_prodraw.geometry.flatten_curve"></a>

#### flatten\_curve

```python
def flatten_curve(p0, p1, p2, p3, tolerance)
```

Points along a cubic after p0, straying no further than the tolerance.

<a id="pillow_prodraw.geometry.split_dashes"></a>

#### split\_dashes

```python
def split_dashes(points, closed, pattern)
```

The runs of a line that a dash pattern leaves drawn.

<a id="pillow_prodraw.geometry.stroke"></a>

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

Polygons that together cover a stroked line.

<a id="pillow_prodraw.document"></a>

# pillow\_prodraw.document

Reads Professional Draw documents and single page files.

These are made of copies of the program's structs, so the offsets here are
those of its memory. Each chunk ends with the sum so far of all its bytes, which
catches a wrong length straight away. See docs/format.md for the layout.

<a id="pillow_prodraw.document.LinkedFile"></a>

## LinkedFile Objects

```python
@dataclass
class LinkedFile()
```

A picture on a page that's kept in a file of its own.

<a id="pillow_prodraw.document.LinkedFile.kind"></a>

#### kind

"bitmap" or "eps"

<a id="pillow_prodraw.document.LinkedFile.path"></a>

#### path

on the Amiga it was made on

<a id="pillow_prodraw.document.LinkedFile.angle"></a>

#### angle

degrees anticlockwise around the middle of its bounds

<a id="pillow_prodraw.document.Page"></a>

## Page Objects

```python
@dataclass
class Page()
```

<a id="pillow_prodraw.document.Page.missing"></a>

#### missing

the LinkedFiles, which aren't drawn

<a id="pillow_prodraw.document.Document"></a>

## Document Objects

```python
@dataclass
class Document()
```

<a id="pillow_prodraw.document.Document.colours"></a>

#### colours

name to RGB

<a id="pillow_prodraw.document.Document.bitmaps"></a>

#### bitmaps

how many bitmap files it refers to

<a id="pillow_prodraw.document.Document.created"></a>

#### created

in the Amiga's local time

<a id="pillow_prodraw.document.Document.parse"></a>

#### parse

```python
@classmethod
def parse(cls, data)
```

Read a whole document.

<a id="pillow_prodraw.document._Parser"></a>

## \_Parser Objects

```python
class _Parser()
```

<a id="pillow_prodraw.document._Parser.begin"></a>

#### begin

```python
def begin(tag)
```

Start a chunk, returning its length.

<a id="pillow_prodraw.document._Parser.check"></a>

#### check

```python
def check()
```

Compare the sum of all bytes since the header, as signed, with the file's.

<a id="pillow_prodraw.document._Parser.colour"></a>

#### colour

```python
def colour(box, offset, name)
```

An object's colour, from the palette unless it has one of its own.

<a id="pillow_prodraw.render"></a>

# pillow\_prodraw.render

Draws objects the way Professional Draw prints it.

This follows PDraw 3.03's PostScript output and the prologue it sends: even-odd
fills, stepped gradients, and lines only where they have a width.

<a id="pillow_prodraw.render.BAND_PIXELS"></a>

#### BAND\_PIXELS

supersampled pixels to hold at once

<a id="pillow_prodraw.render.MAX_DASHES"></a>

#### MAX\_DASHES

in one contour: only a damaged file needs more

<a id="pillow_prodraw.render.shapes"></a>

#### shapes

```python
def shapes(objects)
```

Group the contours of each compound object, such as a letter's.

<a id="pillow_prodraw.render.measure"></a>

#### measure

```python
def measure(objects)
```

The bounds of the ink, in file units, or None if there isn't any.

<a id="pillow_prodraw.render.render"></a>

#### render

```python
def render(objects, bounds, size)
```

Draw an area of a drawing onto white paper of a given size in pixels.

<a id="pillow_prodraw.render._Band"></a>

## \_Band Objects

```python
class _Band()
```

<a id="pillow_prodraw.render._Band.visible"></a>

#### visible

```python
def visible(points)
```

The pixels these points could touch, or None if they're elsewhere.

<a id="pillow_prodraw.render.gradient_steps"></a>

#### gradient\_steps

```python
def gradient_steps(paint, tolerance)
```

The bands of flat colour that make up a gradient, in painting order.

<a id="pillow_prodraw.clip"></a>

# pillow\_prodraw.clip

Reads Professional Draw clip files into plain objects.

Lengths are in file units, 76800 to the inch, with y pointing down. See
docs/format.md for the layout and where each fact about it comes from.

<a id="pillow_prodraw.clip.ANGLE_SCALE"></a>

#### ANGLE\_SCALE

angles are stored as radians times this

<a id="pillow_prodraw.clip.COMPOUND"></a>

#### COMPOUND

a contour of a shape made of several, such as a letter

<a id="pillow_prodraw.clip.SEPARATE"></a>

#### SEPARATE

each segment is stroked on its own, without joins

<a id="pillow_prodraw.clip.FormatError"></a>

## FormatError Objects

```python
class FormatError(ValueError)
```

The file isn't a clip file, or is damaged.

<a id="pillow_prodraw.clip.Bezier"></a>

## Bezier Objects

```python
@dataclass
class Bezier()
```

Knots of (point, incoming handle, outgoing handle), relative to the origin.

<a id="pillow_prodraw.clip.Ellipse"></a>

## Ellipse Objects

```python
@dataclass
class Ellipse()
```

<a id="pillow_prodraw.clip.Ellipse.angle"></a>

#### angle

radians, clockwise on the page

<a id="pillow_prodraw.clip.Grid"></a>

## Grid Objects

```python
@dataclass
class Grid()
```

<a id="pillow_prodraw.clip.Grid.rows"></a>

#### rows

lines between the first and last edges, counting both

<a id="pillow_prodraw.clip.Gradient"></a>

## Gradient Objects

```python
@dataclass
class Gradient()
```

<a id="pillow_prodraw.clip.Gradient.centre"></a>

#### centre

-1 to 1 across the bounds

<a id="pillow_prodraw.clip.Gradient.angle"></a>

#### angle

degrees

<a id="pillow_prodraw.clip.DrawObject"></a>

## DrawObject Objects

```python
@dataclass
class DrawObject()
```

<a id="pillow_prodraw.clip.DrawObject.bounds"></a>

#### bounds

of the geometry including handles; its corner is the origin

<a id="pillow_prodraw.clip.DrawObject.baseline"></a>

#### baseline

start and end points, for the first contour of a letter

<a id="pillow_prodraw.clip.Clip"></a>

## Clip Objects

```python
@dataclass
class Clip()
```

<a id="pillow_prodraw.clip.Clip.width"></a>

#### width

how far to move along after it, in a font

<a id="pillow_prodraw.clip.ClipFile"></a>

## ClipFile Objects

```python
@dataclass
class ClipFile()
```

<a id="pillow_prodraw.clip.ClipFile.colours"></a>

#### colours

name to RGB

<a id="pillow_prodraw.clip.ClipFile.parse"></a>

#### parse

```python
@classmethod
def parse(cls, data)
```

Read a whole clip file.

<a id="pillow_prodraw.clip.ClipFile.to_bytes"></a>

#### to\_bytes

```python
def to_bytes()
```

Write a clip file as PDraw 3 does. Colours are rounded to its 16 levels.

<a id="pillow_prodraw.clip.shape"></a>

#### shape

```python
def shape(kind, data, scale=(1, 1), number="i")
```

Read the geometry of an object.

<a id="pillow_prodraw.writer"></a>

# pillow\_prodraw.writer

Writes clip files, as PDraw 3.03 does at 0x6f1a0.

<a id="pillow_prodraw.writer.clip_file"></a>

#### clip\_file

```python
def clip_file(file)
```

The bytes of a clip file.

