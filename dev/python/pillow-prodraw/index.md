# pillow-prodraw

A [Pillow](https://pillow.readthedocs.io/) plugin that opens documents and
clips from Professional Draw, Gold Disk's vector drawing program for the Amiga.

[![A sunset drawn in Professional Draw 3.03 and opened with this plugin](https://bitplane.net/dev/python/pillow-prodraw/sunset.png)](https://youtu.be/uVoIl3bo5z4)

[Watch it being drawn](https://youtu.be/uVoIl3bo5z4) in Professional Draw, on an emulated Amiga.

```bash
pip install pillow-prodraw
```

```python
import pillow_prodraw  # registers the format
from PIL import Image

with Image.open("drawing.clips") as image:
    image.load(size=(640, 480))
    image.save("drawing.png")
```

Leave out `load()` to draw at 72 DPI, or use `load(dpi=300)`. Each page of
a document is a frame, and so is each clip in a clip file, with its name in
`image.info["name"]`.

Everything is drawn as Professional Draw prints them, on white paper. Colours are
the file's RGB ones, not its CMYK separations.

Documents and single pages from versions 1 to 3 can be read. Bitmaps and EPS
drawings are kept in files of their own, so they aren't drawn. A page that uses
them lists them in `image.info["missing"]`, each with:

- `path`: where it was on the Amiga
- `kind`: `bitmap` or `eps`
- `box`: left, top, right and bottom in inches, before it's turned
- `angle`: degrees to turn it about its middle, as for `Image.rotate()`

Documents also have a `title` and `author` in `image.info`, and a `comment` and
the dates they were `created` and `saved` if those were set.

Fonts (`.pdfont`) have a frame for each character, at 72 point unless you load
them at another size.

`Image.save()` can't write these, as the format holds shapes and not pixels. The
shapes themselves can be written as clips, which Professional Draw 3 opens:

```python
from pillow_prodraw import Clip, ClipFile, Document

document = Document.parse(open("drawing.pdraw", "rb").read())
clips = [Clip(f"Page {n}", page.objects) for n, page in enumerate(document.pages, 1)]
open("drawing.clips", "wb").write(ClipFile(document.colours, clips).to_bytes())
```

What's known about the format is in [docs/format.md](https://bitplane.net/dev/python/pillow-prodraw/format.html).
