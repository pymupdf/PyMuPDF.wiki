# Creating Charts, Symbols, Fun Graphics
PyMuPDF allows creating graphics using PDF draw commands.
Look [here](https://github.com/pymupdf/PyMuPDF-Utilities/tree/master/shapes) and [here](https://github.com/pymupdf/PyMuPDF-Utilities/tree/master/demo) to become inspired. Just a few pictures:

* [cardioid](https://github.com/pymupdf/PyMuPDF-Utilities/blob/master/demo/cardioid.pdf)
* [catacaustic](https://github.com/pymupdf/PyMuPDF-Utilities/blob/master/demo/catacaustic.png)
* [piechart](https://github.com/pymupdf/PyMuPDF-Utilities/blob/master/shapes/piechart1.png)
* [symbols](https://github.com/pymupdf/PyMuPDF-Utilities/blob/master/shapes/symbol-list.pdf)

# Extract Graphics from PDF Pages
Now (2020-09-26) it is also possible to _**extract**_ PDF drawings from a PDF page. This is very different from extracting images! Images are independent files which have been embedded in a PDF.

In contrast to this, **_drawings_** are created by using elementary PDF commands for drawing a line, a rectangle or a curve and giving those items line and fill colors. Drawings **_do not show up_** in the images list ``page.getImageList()`` of a page. Instead, use `page.getDrawings()`; this is a list of dictionaries. Each dictionary contains the information of one drawing.
For more information and a detailed description see [here](https://github.com/pymupdf/PyMuPDF-Utilities/tree/master/extract-graphics).
