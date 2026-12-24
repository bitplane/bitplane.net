# pillow-drawstudio

A [Pillow](https://pillow.readthedocs.io/) plugin that opens drawings (`.dsdr`)
from DrawStudio, Graham and Andy Dean's vector drawing program for the Amiga.

[![An old church by the water, drawn in DrawStudio Lite and opened with this plugin](https://bitplane.net/dev/python/pillow-drawstudio/church.png)](https://youtu.be/i_8etHcvJrQ)

[Watch it being drawn](https://youtu.be/i_8etHcvJrQ) in DrawStudio Lite, on an emulated Amiga.

```bash
pip install pillow-drawstudio
```

```python
import pillow_drawstudio  # registers the format
from PIL import Image

with Image.open("drawing.dsdr") as image:
    image.load(size=(640, 480))
    image.save("drawing.png")
```

Leave out `load()` to draw at 72 DPI, or use `load(dpi=300)`. Each page is a
frame, with its name in `image.info["name"]`.

Everything is drawn as DrawStudio exports it, on white paper. Hidden layers are left
out and greyed ones are pale. A few things differ, so that a drawing looks the same at
any size:

- Lines are exactly as wide as the file says. DrawStudio's come out a pixel wider.
- Patterns grow with the page. DrawStudio's stay the same number of pixels.
- Repeated bitmaps are exactly the right size. DrawStudio rounds them down to a whole
  number of pixels, and sometimes loses one more.
- Drawings go right up to the edge of the page. DrawStudio can leave the last row and
  column of pixels white.
- Pages keep their size when something sticks out past the edge. DrawStudio shrinks
  the page until it all fits.

## Fonts

Drawings name their fonts but don't include them. Give it the Type 1 fonts (`.pfb`
or `.pfa`) you have, one at a time or a folder at once:

```python
pillow_drawstudio.add_fonts("DrawStudio/fonts")
```

Text in any other font is drawn in Pillow's own, stretched to take up the same
space. Those fonts are listed in `image.info["missing_fonts"]`.

## Limits

- `Image.save()` can't write these, as the format holds shapes and not pixels.
- Damaged drawings are refused. To see what can be read of one that's cut short,
  set Pillow's `ImageFile.LOAD_TRUNCATED_IMAGES`.

What's known about the format is in
[bitplane/formats](https://github.com/bitplane/formats/blob/master/formats/d/drawstudio.md).
