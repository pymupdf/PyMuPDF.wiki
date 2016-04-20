Update for version 1.9.0
=========================
Several enhancemenmts have been added to the Pixmap class.

Constructors
=================
With version 1.9.0, a fitz.Pixmap can be created in even **more** ways:

**(1) By providing a memory area in any supported image format (and its length) like so:**

    pic = open("some.xxx", "rb").read()    # get any image (BMP, PNG, JPEG, JXR, GIF, TIFF)
    pix = fitz.Pixmap(pic, len(pic))       # make a pixmap out of it

The attributes of pix (colorspace, origin, width, height, etc.) will be automatically determined by the characteristics of the input image.

(2) By providing an area of plain pixels, that can be taken directly as a ``Pixmap.samples`` attribute, like so:

    pix = fitz.Pixmap(fitz.csRGB, width, height, samples)

Here, ``samples`` must contain an area of plain pixel values (as determined by colorspace). Width and height must also be specified for obvious reasons.

These new overloaded constructors offer significantly more options to deal with images by using fitz.

(3) By using methods implemented on the page, and on the document level. These methods significantly simplify creating images from PDF pages:

    # given a page, one can do this:
    pix = page.getPixmap(matrix = fitz.Identity, colorspace = "rgb")

    # given a document, one can do this (pno is a zero-based integer page number):
    pix = doc.getPagePixmap(pno, matrix = fitz.Identity, colorspace = "rgb")

**(4) By directly creating a pixmap from an image file:**

    pix = fitz.Pixmap("image.file")       # any image of type PNG, BMP, JPEG, JXR, TIFF or GIF


New or Changed Methods
======================
* **NEW: getSize()** returns the length of the pixmap. ``len(pixmap)`` now works and is equal to this!
* **NEW: getColorspace()** returns the fitz.Colorspace of the pixmap.
* **NEW: getIRect()** returns the fitz.IRect of the pixmap.
* **NEW: copyPixmap(src, irect)** copies an area of the pixmap ``src`` to the current pixmap. The area to be copied is determined by the fitz.IRect ``irect``. The pixmaps involved may have different dimensions and colorspaces - the copy mechanism takes care of any mismatches. This method offers a lot of options - have a look at demo and example programs to learn what is possible.
* **CHANGED: clearWith(n [,irect])** now supports clearing only the ``irect`` part of the pixmap. So, if you want (and have the time), you now can easily create a [Sierpinski carpet](https://de.wikipedia.org/wiki/Sierpinski-Teppich#/media/File:Sierpinski_carpet_5.svg) with PyMuPDF ... How about your contribution to provide such a program? :-)
* **NEW: tintWith(red, green, blue)** tints the pixmap image with the specified color components (integer values from 0 to 255). Only works for GRAY and RGB pixmaps. In the case of GRAY, ``(red + green + blue)/3`` is taken as the tinting value.
* **NEW: gammaWith(gamma)** applies a gamma factor (float > 0) to the pixmap image. if gamma is 1.0, nothing will happen. ``gamma < 1.0`` will lighten, ``gamma > 1.0`` will darken the image.
* **NEW: writeImage()** is just an extension of ``writePNG()``. Apart from PNG, it also supports PNM, PAM and TGA formats for saving images in files. While we know that PNG by far is the most popular format on all platforms, the effort to include those other formats was very low ... For anyone looking for yet more options we recommend using PIL / Pillow as either a frontend or backend to PyMuPDF. For both scenarios we have included a demo program.

Some of these new options are contained in new demo programs like ``pixmap.py`` - try them!
