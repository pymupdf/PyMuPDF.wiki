Here we maintain a log of improvements and other general news. Each entry will receive the date and a short description as a headline, followed by some explanatory text. Please also have a look at the Wiki pages for version-specific changes.
From time to time we will delete older entries.
Entry order is last date first.

# 2017-03-21 Supporting Link Manipulations
Links on a PDF page can now be deleted, inserted or modified. Three new methods have been added to the `Page` object: `insertLink()`, `updateLink()` and `deleteLink()`. All of them take one parameter, namely a dictionary as it is contained in the `getLinks()` method of `Page`. These dictionaries are the equivalent of `linkDest` objects (but presented in a handier format - among other reasons).

# 2017-01-19 Documents are now Iterators
Documents can be fully used as iterators over their pages, i.e. things like these are possible now: `for page in doc: <do something with page>`, or `for page in reversed(doc): <do something with page>`. Both will yield doc's `Page` objects in forward or backward direction, respectively. Slicing, however, is not supported.

In addition, synchronization between Python and C level object hierarchies has been improved: whenever a PDF's document structure is changed, or the document is closed or otherwise unavailable, all dependent page, link and annotation objects are freed / invalidated on C and Python levels, respectively. Call it "referential integrity", if you like.

# 2016-12-15 PyMuPDF v1.10.0 is now officially available
This version is based on MuPDF v1.10a. Documentation and the optional material repository are up-todate. Do have a look at the docu!

# 2016-12-02 Preliminary version 1.10.0 is available as a new branch
Version 1.9.3 will be kept as it is now, and we will focus on releasing v1.10.0 anytime soon. Have a look at its documentation to learn about the new features and enhancements [here](https://github.com/JorjMcKie/PyMuPDF-optional-material/blob/1.10.0/doc/PyMuPDF.chm) and [here](https://github.com/rk700/PyMuPDF/blob/1.10.0/doc/PyMuPDF.pdf).

# 2016-11-05 Advance Notice: v1.9.3
This version will contain one major new feature: **support of annotations**. In a preliminary step we will support accessing annotation information for display and information purposes. While MuPDF supports them for all document types (and so will we), the sophistication for PDFs is an order of magnitude higher. If you are interested, look at branches 1.9.3 of this repository and its brother at [optional material](https://github.com/JorjMcKie/PyMuPDF-optional-material). These branches contain fully functional versions that have undergone many tests already. Documentation within there is up-to-date as well.

# 2016-10-29 Four new Document methods
New Document methods `deletePage()`, `deletePageRange()`, `copyPage()`, and `movePage()` are now available. Though their functionalities are part of what is already available with `Document.select()`, they do provide a more direct way to manipulate a PDF document's page tree in simpler situations.

# 2016-10-27 wxPython GUI examples now support Python 3
wxPython GUI programs provided in directories ``demo`` and ``examples`` have been adjusted to support wxPython's Phoenix release (v3.0.3). This also means that they can be run under all Python / bitness versions that are supported by PyMuPDF and wxPython.

# 2016-09-21 Successful Test under Python 3.6 Beta 1 (3.6.0b1)
PyMuPDF runs successfully under the new Python 3.6 version. This has been tested so far under Windows for the 32bit and 64bit versions.

# 2016-08-22 New Version 1.9.2 officially published as a release


# 2016-08-19 New Pixmap Methods and more in v1.9.2
Two new pixmap constructors allow (1) creating pixmaps from images stored inside a PDF, and (2) copying an existing pixmap with colorspace conversion. Two new ``Document`` methods allow listing the images and the fonts used by a PDF page.

# 2016-08-04 Support for Joining PDF Documents in v1.9.2
New document method ``insertPDF()`` allows copying pages from another PDF into the current one in a flexible way. This process preserves links, and - when concatenating full documents - also bookmarks.

# 2016-07-24 Full Unicode Support in setToC() and setMetadata()
Maintenance of bookmark und metadata entries is now possible with the full unicode character range. So far, only the ``PDFDocEncoding`` character set (effectively "latin-1") had been supported, though this was not prominently documented.
Now any unicode character can be used and will be handled appropriatly. For details see the Wiki page(s) for ``setMetadata()`` and ``setToC()``.

# 2016-06-20 Outline Updates now Supported
The new ``Document.setToC(list)`` method replaces all outline items of a PDF document by the entries contained in the Python ``list``. If ``list = []``, the document will no longer have outlines. Output of method ``Document.getToC(simple = True or False)`` can be used as parameter. This also supports incremental saves.

# 2016-06-13 Changeable Metadata, Binary Setups now Contain MD5 Checks
A new ``Document`` method ``setMetadata(m)`` lets you alter a PDF document's metadata dictionary. This also supports incremental saves.

Setup scripts for Windows binary installation now contain an MD5-based check to detect any file version mismatches.

# 2016-05-28 Incremental Save now Possible for PDFs
Saving differential changes directly to an existing PDF is now possible: specifying ``doc.save(doc.name, incremental = True)`` will update ``doc`` in place. This is usually **a lot faster** than rewriting a large file, because changes will just be appended. See separate [Wiki](https://github.com/rk700/PyMuPDF/wiki/Using-Incremental-Saves) page for details.

# 2016-05-28 Rect, IRect and Point Arithmetics
As with matrices, numerical arithmetics functionality has been added to the ``IRect``, ``Rect`` and ``Point`` classes, too. Now you can also freely add and subtract objects across classes: e.g. ``r + ir`` and ``r + x`` are possible where ``r`` is a ``Rect``, ``ir`` an ``IRect`` and ``x`` is a number. This makes handling of these classes a lot more convenient and the code more compact.

**Example 1:** to create the smallest rectangle containing a set of points ``p0``, ``p1``, ..., ``pn`` simply write:

    fitz.Rect(p0, p0) | p1 | ... | pn

**Example 2:** the **intersection** of two rectangles can be written as ``r1 & r2``, their **union** as ``r1 | r2`` - and both can be any of type ``Rect`` or ``IRect``! The type of the result is determined by the leftmost operand, like with all other algebra opeations for matrices, rectangles and points.

# 2016-05-23 Matrix Arithmetics
The ``fitz.Matrix`` class has been extended to emulate numerical arithmetics. For matrices ``m``, ``m1``, ``m2`` expressions like ``m1 * m2``, ``m1 + m2``, ``m1 - m2``, ``-m``, ``abs(m)`` and ``~m`` are now defined and can be used as if dealing with numerical objects (``~m`` denotes the inverse of ``m``). As an example, you should expect ``abs(fitz.Identity - m * ~m) < 3e-7``, depending on how your C-compiler implements floating point arithmetics on your hardware.

# 2016-05-21 Added 10 Methods
All of them are "geometry"-orientend, pertaining to ``Matrix`` (``invert``, ``concat``, ``preTranslate``), ``Point`` (``transform``), ``IRect`` (``intersect``, ``translate``), and ``Rect`` (``intersect``, ``transform``, ``includePoint``, ``includeRect``).

Did you know: if you print ``fitz.__doc__`` you will see a message like this:
    
    PyMuPDF 1.9.1: the Python bindings for the MuPDF 1.9a library,
    created on 2016-05-21  9:06:49


# 2016-05-12 Support of MuPDF 1.9a Released
Support of MuPDF version 1.9a (published on 21st April 2016) by PyMuPDF is now released with a version number of 1.9.1. This MuPDF version indeed just containes minor bug fixes and had no code impact on our bindings. As before, older PyMuPDF versions are still available as GitHub branches.

Appropriate pre-built Windows installations have been published at the same time and can be downloaded from [PyPI](https://pypi.python.org/pypi/PyMuPDF/1.9.1) or from the [optional materials repo](https://github.com/JorjMcKie/PyMuPDF-optional-material/tree/master/binary_setups).

# 2016-04-30 Additional Features Published in the 1.9 Branch
An interesting new method ``Document.select([...])`` is now available. It allows you to define a subset of pages for the currently opened PDF document. Pages outside this subset will be discarded. By saving such subsets you can create new versions of the document (e.g. only odd or even pages, only the pages containing some text, pages in reverse order, etc.). A special note deserves the fact, that the subset document contains all annotations, links and bookmarks of the original, provided they do not point to one of the deleted pages.

# 2016-04-20 MuPDF 1.9 is now Supported
MuPDF 1.9 is final. We have also finished the PyMuPDF upgrade, and will soon be officially releasing the new PyMuPDF version 1.9.0. For anyone using binary installations on Windows, the new version can already now be downloaded from the PyMuPDF optional material [repo](https://github.com/JorjMcKie/PyMuPDF-optional-material).

# 2016-04-15 Support of MuPDF 1.9 is Underway
On April 6, **MuPDF version 1.9-rc1** became avilable. We are already testing our bindings with it. Existing functionality is working fine. So far, we are planning to publish a new PyMuPDF version only **after a final MuPDF 1.9** has been published. A first impression from a PyMuPDF relevant point of view:
* **Performance:** Standard document processing seems to be **a lot faster** (i.e. the ``open - parse - save-a-copy`` sequence). First tests hint at a **doubled speed**!
* **Performance:** Text processing seems to be slower - it currently looks like a 20% performance degradation (which would still be fast enough to be beat every tool else out there by a factor of 50% ...). Let's see what finally is the fact.
* **Performance:** Rendering speed is about the same or faster by a low one digit percentage.
* New image input formats are now supported: we will check whether they make sense to incorporate, or whether a combination of PyMuPDF with PIL / Pillow is just enough.
* New **PDF creation** options are available: this will probably not open attractive functionality extension options for us.
* MuPDF will obviously **never** support **document output other than PDF**. Therefore, they have moved every such code off of the fitz directory into the pdf directory.

# 2016-04-15 Various Enhancements for Demo and Example Programs
``PDF_display.py`` (demo program) and ``wxTableExtract.py`` (example program) among other things now both support encrypted files and scrolling with the mouse wheel. See also separate Wiki of ``wxTableExtract.py``.

# 2016-04-05 New Table Parsing Example Program
A new script in the examples directory lets you recover a table contained in a document's page. Its core is a function that accepts a rectangle to return a Python list of lists (i.e. a matrix) containing the parsed table within the rectangle.

# 2016-03-10 Binaries for Windows Setups
Windows users can now opt to install PyMuPDF without compilation or MuPDF source. This also means that Visual Studio is not required (not even a C compiler) to get PyMuPDF working. Just download the correct ZIP file for your Python version from [here](https://github.com/JorjMcKie/PyMuPDF-optional-material/tree/master/binary_setups), unpack it and perform the setup. Within a few seconds, your PyMuPDF version is ready to use!

# 2016-01-09 New and improved functionality
It is now a lot easier to use basic functions of PyMuPDF, especially when extracting text and creating images. The Pixmap class has been significally extended to provide more options for creating and manipulating images - be it PDF-related or not. Try out the new demo program ``pixmap.py``!

The constructors and ``repr()`` methods of Point, Rect and IRect classes have been extended and improved. E.g. it is now possible to do this: ``rect = fitz.Rect(fitz.Point(0, 0), fitz.Point(100, 100))`` to create the rectangle ``(0, 0, 100, 100)``. If you do ``repr(rect)``, then ``(0.0, 0.0, 100.0, 100.0)`` will be displayed.
