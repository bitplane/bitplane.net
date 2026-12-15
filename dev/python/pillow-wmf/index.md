# pillow-wmf

Open Windows Metafiles (WMF) and Enhanced Metafiles (EMF/EMF+) with Pillow.

```sh
pip install pillow-wmf
```

```python
from PIL import Image
import pillow_wmf  # registers the WMF and EMF loader

with Image.open("drawing.wmf") as image:
    image.load(size=(640, 480))
    image.save("drawing.png")
```

Omit `load()` to draw at the file's own size. An EMF's picture frame is
fitted to the requested size, as `PlayEnhMetaFile` does. A WMF that carries an
embedded EMF draws that EMF. Anything that can't be drawn exactly raises,
rather than giving a partial picture.

An EMF with EMF+ records is drawn as GDI+ draws it. If something in it can't be
drawn yet and the file also carries a GDI version of the picture, that is drawn
instead, and `image.info["wmf_fallback"]` says why. Another mode can be asked
for:

```python
with Image.open("drawing.emf") as image:
    image.load(playback="gdi", size=(640, 480))
```

`"gdi"` draws what `PlayEnhMetaFile` draws, ignoring EMF+. `"gdi+"` draws what
GDI+ draws on a bitmap, and `"gdi+window"` what it draws in a window.
`image.info["wmf_playback"]` says which was used. The GDI+ modes match GDI+
started as version 1, as .NET Framework does; .NET 5 and later start version 2,
whose pictures can differ.

Fonts the file names needn't be installed. Missing ones are replaced with the
closest installed font, or a bundled one, and listed in
`image.info["wmf_font_substitutions"]`. Such text isn't exactly what Windows
would draw with the original font.

Other things drawn only close to what Windows draws, such as the colours of CMYK
and CIELab images (which need Pillow's `ImageCms`) and lines that wrap inside
Thai or Lao words by ICU's dictionaries, are listed in
`image.info["wmf_approximations"]`.

What isn't supported yet is tracked in the
[issues](https://github.com/bitplane/pillow-wmf/issues).

## License

[Code](LICENSE.md) · [Wingdings fallback](src/pillow_wmf/fonts/OFL.txt) ·
[Wine Symbol](src/pillow_wmf/fonts/symbol/COPYING.LIB) ·
[Liberation Sans](src/pillow_wmf/fonts/liberation/LICENSE) ·
[FOGRA39L profile](src/pillow_wmf/profiles/README.md) ·
[Thai and Lao word lists](src/pillow_wmf/emfplus/dictionaries/LICENSE)
