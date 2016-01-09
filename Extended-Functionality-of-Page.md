Several fitz / PyMuPDF capabilities can now directly be accessed on the fitz.Page level. The most important are:

getPixmap
=========
``page.getPixmap(matrix=mat, colorspace="RGB")`` creates a pixmap for the page. Transformation Matrix and desired colorspace can be specified.

Under the hood, DisplayList and Device objects are still created and pointed to by the page object for potential reuse.

getText
=======
``page.getText(output = "text")`` extracts the text of a page. The output parameter controls whether text, html, json or xml format is being produced.

Under the hood, DisplayList, Device, TextSheet and TextPage objects are still created and pointed to by the page object. The existing extraction methods ``TextPage.extractXXX()`` are of course being used.

searchFor
=========
``page.searchFor(string, hit_max=16)`` does the same thing as ``TextPage.search(...)`` - just directly on the page level.