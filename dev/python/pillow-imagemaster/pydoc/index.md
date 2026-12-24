<a id="pillow_imagemaster"></a>

# pillow\_imagemaster

Amiga Imagemaster image plugin for Pillow.

Import this module to register the formats with Pillow::

    import pillow_imagemaster
    from PIL import Image

    with Image.open("picture.pmbc") as image:
        image.save("picture.png")

It opens PMBC and TRIM pictures, masks, UPB8 brushes, catalogue entries and two kinds of
film strip. It saves the pictures, masks and brushes.

<a id="pillow_imagemaster.planes"></a>

# pillow\_imagemaster.planes

What the formats share: separate colours, and masks.

<a id="pillow_imagemaster.planes.join"></a>

#### join

```python
def join(planes)
```

Turn separate colours into pixels.

<a id="pillow_imagemaster.planes.open_mask"></a>

#### open\_mask

```python
def open_mask(mask)
```

Imagemaster marks what's inside a shape with 1. Make that 255, and leave other masks as they are.

<a id="pillow_imagemaster.planes.save_mask"></a>

#### save\_mask

```python
def save_mask(mask)
```

The opposite of open_mask.

<a id="pillow_imagemaster.planes.check_size"></a>

#### check\_size

```python
def check_size(image, name)
```

Refuse a picture that's too big for the program.

<a id="pillow_imagemaster.planes.ColoursDecoder"></a>

## ColoursDecoder Objects

```python
class ColoursDecoder(ImageFile.PyDecoder)
```

Reads all of the red, then all of the green, then all of the blue.

<a id="pillow_imagemaster.differences"></a>

# pillow\_imagemaster.differences

Packing and unpacking of the colour planes in a TRIM picture.

Each value is stored as its difference from the one to its left or the one above. The differences are
numbered from the most common to the least, and the numbers are packed in tiles of 16x16, where low
numbers take fewer bits. The layout is described at
https://github.com/bitplane/formats/blob/master/formats/t/trim-imagemaster.md

<a id="pillow_imagemaster.differences.Reader"></a>

## Reader Objects

```python
class Reader()
```

Takes planes from the data of a picture.

<a id="pillow_imagemaster.differences.Reader.byte"></a>

#### byte

```python
def byte()
```

The next byte.

<a id="pillow_imagemaster.differences.Reader.values"></a>

#### values

```python
def values(count)
```

The next group of packed values.

<a id="pillow_imagemaster.differences.Reader.plane"></a>

#### plane

```python
def plane(width, height, forgiving=False)
```

One colour, as a value for each pixel. When forgiving, what's missing at the end is left black.

<a id="pillow_imagemaster.differences.pack_values"></a>

#### pack\_values

```python
def pack_values(values)
```

Pack a group of values.

<a id="pillow_imagemaster.differences.pack_plane"></a>

#### pack\_plane

```python
def pack_plane(plane, width)
```

Pack one colour, given as a value for each pixel.

<a id="pillow_imagemaster.trimmask"></a>

# pillow\_imagemaster.trimmask

Packing and unpacking of the mask in a TRIM picture.

A count of 1 to 127 repeats the next value. Any other count, taken as negative, copies that many values.

Every version of Imagemaster spoils the groups that it copies. The first value of the file goes in one place
too late, and after that the second value of each group does, along with all that follow it. The gap keeps a stray
value, which is the same all through the file, and the last value is left out. It's usually the next group's first.

The stray value is whatever was in memory, so a few files could be read either way. Those are mended too, because no
other program is known to write them.

<a id="pillow_imagemaster.trimmask.unpack_mask"></a>

#### unpack\_mask

```python
def unpack_mask(data, count)
```

A value for each pixel. Any that are missing at the end are 0, as they are in Imagemaster.

<a id="pillow_imagemaster.trimmask.pack_mask"></a>

#### pack\_mask

```python
def pack_mask(mask)
```

The packed values. If any were copied, they start with a group of 1 to show that they don't need mending.

<a id="pillow_imagemaster.trim"></a>

# pillow\_imagemaster.trim

Opens and saves TRIM pictures as Pillow images.

<a id="pillow_imagemaster.trim.TrimImageFile"></a>

## TrimImageFile Objects

```python
class TrimImageFile(ImageFile.ImageFile)
```

A picture from Imagemaster. If it has a mask, that becomes its alpha.

<a id="pillow_imagemaster.trim.TrimDecoder"></a>

## TrimDecoder Objects

```python
class TrimDecoder(ImageFile.PyDecoder)
```

Unpacks the colours, which come one after another.

<a id="pillow_imagemaster.chunks"></a>

# pillow\_imagemaster.chunks

The IFF files that some of the formats are kept in.

<a id="pillow_imagemaster.chunks.is_form"></a>

#### is\_form

```python
def is_form(prefix, kind)
```

Whether the first 12 bytes start an IFF file of this kind.

<a id="pillow_imagemaster.chunks.find_chunks"></a>

#### find\_chunks

```python
def find_chunks(file)
```

The name, place and length of each chunk, from the first one on.

<a id="pillow_imagemaster.chunks.read_chunk"></a>

#### read\_chunk

```python
def read_chunk(file, start, length, forgiving=False)
```

The data of a chunk.

<a id="pillow_imagemaster.chunks.make_form"></a>

#### make\_form

```python
def make_form(kind, chunks)
```

An IFF file made of named chunks.

<a id="pillow_imagemaster.film"></a>

# pillow\_imagemaster.film

Opens Imagemaster's film strips as Pillow images with many frames.

<a id="pillow_imagemaster.film.FilmImageFile"></a>

## FilmImageFile Objects

```python
class FilmImageFile(ImageFile.ImageFile)
```

A film strip. Its frames are in the order that Imagemaster plays them.

<a id="pillow_imagemaster.film.FilmDecoder"></a>

## FilmDecoder Objects

```python
class FilmDecoder(ImageFile.PyDecoder)
```

Puts together the planes, which hold a bit of each pixel.

<a id="pillow_imagemaster.blocks"></a>

# pillow\_imagemaster.blocks

Packing and unpacking of the 8x8 blocks that a PMBC picture is made of.

Colours are packed separately, as planes of 64 values. The layout is described at
https://github.com/bitplane/formats/blob/master/formats/p/plane-minimizing-bitmap.md

<a id="pillow_imagemaster.blocks.Reader"></a>

## Reader Objects

```python
class Reader()
```

Takes blocks from the data of a picture, after its header.

<a id="pillow_imagemaster.blocks.Reader.take"></a>

#### take

```python
def take(count)
```

The next few bytes.

<a id="pillow_imagemaster.blocks.Reader.plane"></a>

#### plane

```python
def plane(mode)
```

The 64 values of a plane, whose first byte has been read.

<a id="pillow_imagemaster.blocks.Reader.block"></a>

#### block

```python
def block(masked)
```

The planes of a block: red, green, blue, and the mask if there is one.

<a id="pillow_imagemaster.blocks.pack_plane"></a>

#### pack\_plane

```python
def pack_plane(values)
```

The mode of a plane, and the shortest data that holds its 64 values.

<a id="pillow_imagemaster.blocks.pack_block"></a>

#### pack\_block

```python
def pack_block(planes)
```

Pack the red, green and blue planes of a block, and its mask if it has one.

<a id="pillow_imagemaster.catalogue"></a>

# pillow\_imagemaster.catalogue

Opens the entries of Imagemaster's catalogues as Pillow images.

<a id="pillow_imagemaster.catalogue.CatalogueImageFile"></a>

## CatalogueImageFile Objects

```python
class CatalogueImageFile(ImageFile.ImageFile)
```

A small copy of a picture. What it says about the original is in `info`.

<a id="pillow_imagemaster.pmbc"></a>

# pillow\_imagemaster.pmbc

Opens and saves PMBC pictures as Pillow images.

<a id="pillow_imagemaster.pmbc.PmbcImageFile"></a>

## PmbcImageFile Objects

```python
class PmbcImageFile(ImageFile.ImageFile)
```

A picture from Imagemaster or Image Professional. If it has a mask, that becomes its alpha.

<a id="pillow_imagemaster.pmbc.PmbcDecoder"></a>

## PmbcDecoder Objects

```python
class PmbcDecoder(ImageFile.PyDecoder)
```

Unpacks the blocks, which run from left to right and then down.

<a id="pillow_imagemaster.morph"></a>

# pillow\_imagemaster.morph

Opens the film strips of WinImages:morph as Pillow images with many frames.

<a id="pillow_imagemaster.morph.MorphImageFile"></a>

## MorphImageFile Objects

```python
class MorphImageFile(ImageFile.ImageFile)
```

A film strip in 24-bit colour, from Black Belt's program for Windows.

<a id="pillow_imagemaster.errors"></a>

# pillow\_imagemaster.errors

What goes wrong when a file can't be read.

<a id="pillow_imagemaster.errors.ImagemasterError"></a>

## ImagemasterError Objects

```python
class ImagemasterError(OSError)
```

The data isn't a valid picture.

<a id="pillow_imagemaster.errors.Truncated"></a>

## Truncated Objects

```python
class Truncated(ImagemasterError)
```

The data ends before the picture does.

<a id="pillow_imagemaster.mask"></a>

# pillow\_imagemaster.mask

Opens and saves Imagemaster's mask files as Pillow images.

<a id="pillow_imagemaster.mask.MaskImageFile"></a>

## MaskImageFile Objects

```python
class MaskImageFile(ImageFile.ImageFile)
```

A shape saved from Imagemaster: white inside, black outside.

<a id="pillow_imagemaster.mask.MaskDecoder"></a>

## MaskDecoder Objects

```python
class MaskDecoder(ImageFile.PyDecoder)
```

Unpacks the values, which run from left to right and then down.

<a id="pillow_imagemaster.upb8"></a>

# pillow\_imagemaster.upb8

Opens and saves UPB8 brushes as Pillow images.

<a id="pillow_imagemaster.upb8.Upb8ImageFile"></a>

## Upb8ImageFile Objects

```python
class Upb8ImageFile(ImageFile.ImageFile)
```

A brush from REG-Paint. If it has a mask, that becomes its alpha.

<a id="pillow_imagemaster.upb8.Upb8Decoder"></a>

## Upb8Decoder Objects

```python
class Upb8Decoder(ImageFile.PyDecoder)
```

Reads the pixels and then the mask, and looks up the colours.

