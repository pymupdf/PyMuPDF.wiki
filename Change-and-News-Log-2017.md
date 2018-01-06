Here we maintain a log of improvements and other general news. Each entry will receive the date and a short description as a headline, followed by some explanatory text. Please also have a look at the Wiki pages for version-specific changes.
From time to time we will delete older entries.
Entry order is last date first.

# 2017-12-31 PyMuPDF v1.12.1
A supplement version has been published, which includes a few bug fixes and an enhancement to the new `Page.getTextBlocks` method, which allows to also get position information for images on a page, without actually extracting the image content. This improves layout analysis of pages, which some users requested, without having to use the detour of method `TextPage.extractJSON`. For an example, have a look at [layout-analyzer.py](https://github.com/JorjMcKie/PyMuPDF-Utilities/blob/master/layout-analyzer.py).

# 2017-12-15 MuPDF v1.12.0 / PyMuPDF v1.12.0
Official MuPDF v1.12.0 has been published (2017-12-13). Today I updated the corresponding new branch 1.12.0 of PyMuPDF. It has been tested on windows with Python ranging from 2.7 to 3.7 alpha. I need to wait for tests on other platforms before making this the new master branch. See [here](https://github.com/rk700/PyMuPDF/wiki/Changes-in-Version-1.12.0) for a changes overview.


# 2017-11-17 Extended Font Support Coming with v1.11.2
Up to now, our text insertion methods only worked with 1-byte character fonts - so-called "simple fonts" (**Type1** and **TrueType**). We are in the process to also support for example **Type0** fonts. A first version can be found in branch "1.11.2". With this you can for example insert Chinese text. We will be making this an official release once `insertTextBox()` is also fully tested and some minor performance improvements have been implemented.

# 2017-11-01 Python Wheels for MS Windows
Windows users can also install PyMuPDF based on binary wheels. This option is available via the standard `pip install pymupdf` (which downloads from PyPI). ZIP file based binaries continue to be available. If special wheels are required (e.g. for non-standard Python installations), they can also be downloaded from the optional material [repository](https://github.com/JorjMcKie/PyMuPDF-Optional-Material) or directly from [here](https://github.com/JorjMcKie/PyMuPDF-wheels).

# 2017-10-14 Support Masked Images and Shapes with Text
The Pixmap class now allows to **create** an alpha channel and to directly **manipulate** it. This allows recreating masked images contained PDF files. The new Shape class now also supports methods `insertText()` and `insertTextBox()`.

# 2017-10-12 Support Extraction and Update of XML Metadata
While PyMuPDF contains no support for handling XML syntax, it was always possible to extract document text in XML format. It is now also possible to extract and update XML based PDF metadata. So Python users now have a way to deal with this information, too.

# 2017-09-06 Changed `draw-sines.py`
The function images can now be drawn in any direction - not only horizontally or vertically. Just position the two points where ever you like.

# 2017-08-17 New demo `draw-sines.py`
This script draws complete (360°) sine and cosine curves on a new PDF, using Bézier curves. Because it can draw either horizontally or vertically, the script can also be used to draw the arcus functions.

# 2017-07-30 Printing the Color Database
Folder [examples](https://github.com/rk700/PyMuPDF/tree/master/examples) contains scripts to produce PDF documents of all 540 colors in the color database - either sorted by  RGB or by **hue / saturation / value**.

# 2017-07-07 Support of Pie Charts
The new `Page` method `drawSector()` does what the name implies. This is a simple-to-use tool for creating basic circular pie charts. See demo scripts.

# 2017-07-05 Color Database
The impressive GUI package [wxPython](https://wxpython.org/) contains over 540 definitions of RGB color definitions as triples of integers. We have imported and modified this "database" for optionally accessing PDF-compatible RGB float triples by color name, e.g. ``yellow = getColor("yellow")`` delivers `(1, 1, 0)`. This function must first be made available by ``from fitz.utils import getColor``.

# 2017-07-05 More Draw Methods
Two more draw methods added to `Page` class: `drawCurve()` and `drawBezier()`. Both draw cubic Bézier curves, but with different programming effort. We have also added two new scripts to make use of them. Scripts `spumoni.py` and `pencil.py` re-implement images of the RportLab User Guide, but with using PyMuPDF only - just to demonstrate the power PyMuPDF has these days ...

# 2017-06-29 Finding Glyph Widths in Fonts
A new "low-level" method lets you find out the width of single characters in a font: glyphs. This is the basis for the new `Page` method `insertTextbox`: given a rectangle, a text string is written into it, such that it only uses space within the rectangle, including re-arranging words across lines and left, right, center or justified alignments.

Furthermore, `drawRect` paints a rectangle with all the options known from `drawPolyline`.

# 2017-06-20 Added more draw methods
For simple graphics on PDF pages, a number of draw methods are now available: `drawLine()`, `drawPolyline()` which draws several line segments and also polygons (rectangles, triangles), `drawCircle()` specifying center and radius, and `drawOval()` specifying the containing rectangle.

# 2017-06-14 Add drawLine() method to PDF pages
Method `drawLine()` draws a line on a page. Specify start and end point and optionally line thickness, color and dashing properties.

The restriction to PDF Base-14-Fonts for methods `Document.insertPage()` and `Page.insertText()` has been lifted: a fontfile may now be specified to use a font of the system instead.

# 2017-06-11 Windows XP Support
We can confirm that PyMuPDF and the [pre-generated binaries](https://github.com/JorjMcKie/PyMuPDF-optional-material) also run on Windows XP platforms. I have done basic tests on a virtual WinXP SP2 32bit machine with Python 3.4 (the latest Python version for Win XP).


# 2017-05-26 New PDF creation features
Out of a personal requirement, I have added features to add new pages to a PDF (either empty or filled with some text), and to insert text and images to existing pages. Such changes are permanent (as opposed to annotations) and may e.g. be used to "stamp" pages with some logo or overlay them with a watermark.

# 2017-05-17 PyMuPDF v1.11.0 is now available
The new release is actually available since beginning of May. We have, however, used the time since then to enlarge its functionality somewhat: PyMuPDF now fully supports PDF embedded files - see [here](https://github.com/rk700/PyMuPDF/wiki/Dealing-with-Embedded-Files). We also have started a path to create and modify PDFs on a more granular level - see [here](https://github.com/rk700/PyMuPDF/wiki/How-to-Insert-new-PDF-Pages-and-Images).


# 2017-04-28 PyMuPDF v1.11.0 available in a new branch
We have created branch 1.11.0 which contains a new version compatible with MuPDF v1.11. Before switching this over to a new release as master, final functional additions are in the pipeline.

We already **have** included support for PDF `/EmbeddedFiles`. With this feature one can attach arbitrary data to a PDF (similar to a ZIP archive). You may want to have a look at 4 new example scripts that make use of this.


# 2017-04-11 MuPDF 1.11 is released
The announcement says `"this is primarily a bug fix release."` However, support for PDF **portfolios** is contained in MuPDF v1.11. This is quite similar to using PDFs like ZIP archives: you can bundle all sorts of files and store them together in one PDF. I am investigating if anything worthwhile of the changes should be included in PyMuPDF. Due do some (minor) API changes, PyMuPDF source for MuPDF 1.10 can not directly be used with MuPDF 1.11 code. I am planning to create a 1.11.0 branch where PyMuPDF will be published as a pre-release, before finally switching over - some weeks in the future. The current PyMuPDF functionality does already work - once those minimal API adjustments are being made.


# 2017-03-21 Supporting Link Manipulations
Links on a PDF page can now be deleted, inserted or modified. Three new methods have been added to the `Page` object: `insertLink()`, `updateLink()` and `deleteLink()`. All of them take one parameter, namely a dictionary as it is contained in the `getLinks()` method of `Page`. These dictionaries are the equivalent of `linkDest` objects (but presented in a handier format - among other reasons).

Have a look at the new example GUI script `PDFLinkMaint.py` (wxPython Phoenix version).

# 2017-01-19 Documents are now Iterators
Documents can be fully used as iterators over their pages, i.e. things like these are possible now: `for page in doc: <do something with page>`, or `for page in reversed(doc): <do something with page>`. Both will yield doc's `Page` objects in forward or backward direction, respectively. Slicing, however, is not supported.

In addition, synchronization between Python and C level object hierarchies has been improved: whenever a PDF's document structure is changed, or the document is closed or otherwise unavailable, all dependent page, link and annotation objects are freed / invalidated on C and Python levels, respectively. Call it "referential integrity", if you like.
