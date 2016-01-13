Several new methods have been added to the Pixmap class.

New Constructors
=================
So far, a pixmap could only be constructed by providing a fitz.Colorspace and a fitz.IRect. Now, a fitz.Pixmap can be created in two more ways:

(1) By providing a memory area in PNG image format (and its length) like so:

    pic = open("some.png", "rb").read()    # get the image
    pix = fitz.Pixmap(pic, len(pic))       # make a pixmap out of it

The attributes of pix (colorspace, origin, width, height, etc.) will be automatically determined by the characteristics of the input image.

(2) By providing an area of plain pixels, that can be taken directly as a ``Pixmap.samples`` attribute, like so:

    pix = fitz.Pixmap(fitz.Colorspace(fitz.CS_RGB), width, height, samples)

Here, ``samples`` must contain an area of plain pixel values (as determined by colorspace). Width and height must also be specified for obvious reasons.

These new overloaded constructors offer significantly more options to deal with images by using fitz.

New Methods
===========
* **getSize()** returns the length of the pixmap. ``len(pixmap)`` now works and is equal to this!
* **getColorspace()** returns the fitz.Colorspace of the pixmap.
* **getIRect()** returns the fitz.IRect of the pixmap.
* **copyPixmap(src, irect)** copies an area of the pixmap ``src`` to the current pixmap. The area to be copied is determined by the fitz.IRect ``irect``. The pixmaps involved may have different dimensions and colorspaces - the copy mechanism takes care of any mismatches. This method offers a lot of options - have a look at demo and example programs to learn what is possible.
* **clearIRectWith(n, irect)** only clears the fitz.IRect ``irect`` part of the pixmap to the value 0 <= n <= 255. So, if you want (and have the time), you now can easily create a [Sierpinski carpet](https://de.wikipedia.org/wiki/Sierpinski-Teppich#/media/File:Sierpinski_carpet_5.svg) with PyMuPDF ... How about your contribution to provide such a program? :-)

Some of these new options are contained in new demo programs like ``pixmap.py`` - try them!
