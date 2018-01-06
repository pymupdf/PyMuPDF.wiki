This is an extension of version 1.12.0.

* New method `Page.showPDFpage` displays another's PDF page. This is a **vector** image and remains precise across zooming. Both involved documents must be PDF.

* New method `Page.getSVGimage` creates an SVG image from the page. The return is a unicode text string, which can be saved in a ``.svg`` file.

* Method `Page.getTextBlocks` now accepts an additional bool parameter "images". If set to true (default is false), images contained in the `TextPage` are included in the produced list and thus allow detecting areas with rendered images.

* Minor bug fixes.

* "text" result of `Page.getText` concatenates all lines within a block using a single space character. MuPDF's original uses "\n" instead, producing a rather ragged output.

* New properties of `Page` objects `Page.MediaBoxSize` and `Page.CropBoxPosition` provide more information about a page's dimensions. For non-PDF files (and for most PDF files, too) these will be equal to `Page.rect.bottom_right`, resp. `Page.rect.top_left`. `/CropBox` is a subset of `/MediaBox`, and normally they are equal. If not, then `Page.bound()` returns the `/CropBox` and sets `x0 = y0 = 0`. `Page.CropBoxPosition` and `Page.MediaBoxSize` are then required to correctly determine location of items on a page (done for example by class `Shape`).
