# pillow-imagemaster

A [Pillow](https://pillow.readthedocs.io/) plugin for the picture formats of Black Belt
Systems, who made Imagemaster, Image Professional and REG-Paint for the Amiga, and
WinImages for Windows.

[![A buffalo on the plains with a storm behind it, painted in Imagemaster and opened with this plugin](https://bitplane.net/dev/python/pillow-imagemaster/buffalo.png)](https://youtu.be/RNxZatjfOiI)

[Watch it being painted](https://youtu.be/RNxZatjfOiI) in Imagemaster, on an emulated Amiga.

```bash
pip install pillow-imagemaster
```

```python
import pillow_imagemaster  # registers the formats
from PIL import Image

with Image.open("picture.pmbc") as image:
    image.save("picture.png")

Image.open("photo.png").convert("RGB").save("photo.trm")
```

| Format | Files | What it is | Opens as | Saves |
|---|---|---|---|---|
| `PMBC` | `.pmbc` | lossless 24-bit picture | `RGB`, `RGBA` | `L`, `RGB`, `RGBA` |
| `TRIM` | `.trm`, `.trim` | lossless picture, usually smaller than PMBC | `L`, `LA`, `RGB`, `RGBA` | the same |
| `IMMK` | `.msk` | mask | `L` | `1`, `L` |
| `UPB8` | `.br8` | REG-Paint brush, up to 256 colours | `P`, `RGBA` | `L`, `P`, `RGB`, `RGBA` |
| `IMFM` | `.flm` | film strip, 96x60 frames | `L`, `P` | no |
| `MFLM` | `.flm`, `.mflm` | 24-bit film strip from WinImages:morph | `RGB` | no |
| `ICAT` | `.icat` | catalogue entry, a small copy of a picture | `RGB` | no |

Pictures can be up to 32767 pixels wide and high, which is the most that Imagemaster will
open.

## Masks

Imagemaster gives a picture a mask when you cut out a shape. It marks the inside with 1,
which would be almost invisible as alpha, so a mask of only 0 and 1 is opened as 0 and
255. Any other mask is opened as it is.

The programs have no half see-through pixels. Anything but 0 is solid. Soft edges are kept
in the file, but look hard on the Amiga, and REG-Paint throws them away when it saves.

## TRIM

`info["comment"]` is the picture's note and `info["dpi"]` its dots per inch. Both can be
given to `save()` too.

```python
image.save("photo.trm", comment="The harbour at dusk", dpi=(75, 75))
```

## Brushes

A brush with one see-through colour opens as `P`, with the colour's number in
`info["transparency"]`. One that was cut out by hand has a mask, and opens as `RGBA`.

Saving `RGB` or `RGBA` needs 256 colours or fewer. Use `quantize()` first if there are
more. For REG-Paint, keep brushes under 798 pixels wide. It crashes when it saves wider
ones.

## Film strips

`seek()` moves between the frames, in the order that they're played. The files don't say
how fast to play them.

Imagemaster and WinImages:morph both call their film strips `.flm`, but the formats are
different. The plugin looks inside to tell which is which. In Imagemaster's, places in the
strip that were never filled are frames too, all in one colour.

## Catalogues

Imagemaster keeps an `.icat` file for each picture in a catalogue. It has a copy of the
picture, up to 96x60, and `info` says what the original was:

```python
with Image.open("sunset.icat") as image:
    print(image.info["path"], image.info["original_size"])  # SYS:out/sunset.trim (640, 400)
```

There's also `name`, `created`, `catalogued`, `original_format`, `original_depth`,
`original_dpi`, `has_note` and `has_mask`. The dates are text, as in the file. Any after
28 February 2000 are a day ahead, because Imagemaster thinks it wasn't a leap year.

The copy's pixels are 44 wide for every 52 high, so it looks a little flat on a modern
screen. Make it 52/44 times as high to put that right.

## Damaged files

A file that ends too early raises `OSError`. To open what's there, set
`ImageFile.LOAD_TRUNCATED_IMAGES = True`.

Imagemaster has a few faults of its own:

- Its PMBC writer loses some pixels in pictures whose width isn't a multiple of 8. They
  aren't in the file, so they can't be brought back.
- Its TRIM writer spoils masks that have single pixels in them. This plugin mends those.
  Masks of only two values nearly always come back whole. In soft or noisy ones the last
  pixel can stay wrong, and about 1 in 127 where no two neighbours are the same.
- It misreads the last column of a TRIM picture whose width is 1 more than a multiple of
  16. The file is fine, and opens properly here.

Files saved by this plugin don't have the first two faults.

## How it was checked

The original programs ran next to this one, in emulators. Each opened files that the
other had saved, and the pixels were compared. For PMBC and TRIM that was thousands of
generated pictures, and files saved here were never bigger than theirs. TRIM was checked
with four versions of Imagemaster, from R/t 1.00 to 1.60. Imagemaster's film strips were
compared with what it shows on the screen.

Imagemaster 1.60 made 44 catalogue entries, and its own code for reading them got the same
pixels as this plugin. No film strip from WinImages:morph has turned up. The layout comes
from the program, and Imagemaster's module for them loaded the same pixels from strips made
to match it.

PMBC, TRIM, masks, brushes and `IMFM` were also worked out a second time, from the
programs alone, without looking at this code. The two readers were then compared on about
180 unusual files.

The samples in `tests/data` come from drawings made for this project. The original programs
saved all of them but the WinImages:morph strip. Only two real files from the time have
turned up, a PMBC and a grey TRIM. Both open with the same pixels as in the original
programs.

The [formats collection](https://github.com/bitplane/formats) describes each layout:
[PMBC](https://github.com/bitplane/formats/blob/master/formats/p/plane-minimizing-bitmap.md),
[TRIM](https://github.com/bitplane/formats/blob/master/formats/t/trim-imagemaster.md),
[masks](https://github.com/bitplane/formats/blob/master/formats/i/imagemaster-mask.md),
[UPB8](https://github.com/bitplane/formats/blob/master/formats/u/upb8.md),
[film strips](https://github.com/bitplane/formats/blob/master/formats/i/imagemaster-film-strip.md),
[WinImages film strips](https://github.com/bitplane/formats/blob/master/formats/w/winimages-morph-film-strip.md)
and [catalogue entries](https://github.com/bitplane/formats/blob/master/formats/i/imagemaster-catalogue.md).

Imagemaster 1.60 is [free on Aminet](https://aminet.net/package/gfx/edit/ImageMaster).
