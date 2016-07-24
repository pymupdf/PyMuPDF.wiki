Here we maintain a log of improvements and other general news. Each entry will receive the date and a short description as a headline, followed by some explanatory text. Please also have a look at the Wiki pages for version-specific changes.
From time to time we will delete older entries.
Entry order is last date first.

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

Example 1: to create the smallest rectangle that contains a set of points ``p0``, ``p1``, ..., ``pn`` you can simply write:

    fitz.Rect(p0, p0) | p1 | ... | pn

Example 2: the intersection of two rectangles can be written as ``r1 & r2``, their union as ``r1 | r2`` - and both can be any of type ``Rect`` or ``IRect``!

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

# 2015-12-08: PyMuPDF 1.8 is now officially released
All documentation is up-to-date (including new performance data), and the [PyPI Python Package Index](https://pypi.python.org/pypi?:action=display&name=PyMuPDF&version=1.8.0) entry of PyMuPDF is updated as well.

# 2015-11-20: Cleaning up PyMuPDF
Simplifying PyMuPDF installation was a good thing - but it seems: only for Windows. We therefore have slimmed down PyMuPDF to only contain data vital to generate the bindings.
Everyone interested in Windows-specific simplifications will now have to download a sub-module. This sub-module contains MuPDF object code in *.lib files, and also the Windows-specific format of the help file (chm).

In this way, Windows users can keep their installation simple and free of Visual Studio if and when required, without entangling users of other platforms.

# 2015-11-15: MuPDF 1.8 is now supported
The Linux and Windows libraries have been updated to support MuPDF 1.8, respective minor changes to the documentation have also been made.

# 2015-11-04: Supporting MuPDF 1.8
We have started work to support MuPDF 1.8, which is available for download since 22nd October 2015. For PyMuPDF this means no changes to the API. Whether there are new functions worth considering in our binding remains under investigation. Please do voice your opinion if you think otherwise.

We have already created a Windows version of PyMuPDF 1.8.0 and are testing it - so far no issues. Stress tests hint at **significant performance gains**, e.g. in text extraction (more than 2 times faster!). We will of course publish the new version as soon as we have it completed.

# 2015-08-07: Successfull Test on Windows 10
We have tested several examples and demos on a Windows 10 machine and found no problems.
**Note:**
Not even a new setup was required: I just copied the fitz files over to the Win 10 system and everything worked instantly.

# 2015-07-29: Added An extractJSON() Example
A new utility, PDF2TextJS.py has been added to demonstrate the use of this method as a PDF to text extraction utility.
Also, names in the examples directory have been changed to become shorter and more reflect what they actually do.

# 2015-07-27: Added New Text Extraction Functionality
Several new options have been added to extract text from document pages: Apart from method ``TextPage.extractText()`` we have added new methods ``TextPage.extractHTML()``, ``TextPage.extractJSON()`` [a big thank you again to @deepgully!!] and ``TextPage.extractXML()`` to the ``TextPage`` class. As their names suggest, they all extract a page's text, but in different formats: as plain text, html, json or xml format. The level of formatting detail supplied along with the extracted text increases in this sequence. You now have a full range of options to extract all text of a document, bargaining processing speed against formatting precision. Documentation is up-to-date - have a look!

# 2015-07-07: Added support for GRAY and CMYK colorspaces
PyMuPDF now supports rendering images in colorspaces GRAY (CS_GRAY) and CMYK (CS_CMYK) - thanks to @deepgully.

# 2015-07-06: Extended the Document class to support data streams
Documents can now be created from memory areas containing supported document content. I.e. a file is no longer needed to construct a document object. Update from 23rd June has been extended: ``Document.save()`` now supports **all** MuPDF write options. Updated documentation accordingly.

# 2015-06-23: Extended Document.save() Method
The ``Document.save()`` method now supports additional options for cleaning / compressing the to-be-saved copy of a document - much like the ``mutool clean`` standalone utility's options.

# 2015-06-15: Revisited documentation
This documentation update focusses on using the Matrix class. Those ominous parameters ``[a,b,c,d,e,f]`` and the three matrix methods are now explained in detail. A separate chapter contains illustrations of the matrix effects.

# 2015-06-11: Simplified Setup / Installation
Created library directories for MuPDF generated object code. With these, generating MuPDF code is no longer required.

# 2015-06-10: Finished draft of new documentation
Version 1.7 documentation is finished and up to date with the software. Apart from the HTML main version, there also exist copies in following formats: CHM (Windows compiled help), EPUB (e-book) and PDF.

# 2015-06-09: Added PDF version to documentation
A PDF version of the documentation has been added. All versions of the doc's are in sync (html,epub, chm and pdf).

# 2015-06-07: Created / populated examples directory
Ths directory will contain examples for using python-fitz. These should be programs / solutions / snippets that are complete and usable.  
All examples should comply with the repository's license, see COPYING.

# 2015-06-05: Added documentation files in CHM and EPUB formats
These files are drafts with the same status as the html version. Unfortunately, I am not (yet) able to create PDFs with my Windows system.

# 2015-06-04: Added an ``extractText`` function
A new function has been added to the ``TextPage`` class: ``extractText``. This function extracts all text from a page as one string in UTF-8 encoding.

# 2015-06-04: Include a close function to fitz.Document
A new close-function has been added to the document class. It will close the resp. input file, so that it can be deleted / overwritten by the running process.  
Remaining issue: the fitz function "fz_drop_document" should be used instead of "pdf_close_document". Before this can be done, we need to find a way to find and then remove all references to the ``Document`` instance.

# 2015-06-03: Preliminary draft of documentation
There now exists a directory ``doc/html``. It contains a start for the new documentation. Pages close to completion are the tutorial and the document page.

# 2015-06-03: Table of Contents
``Document`` now contains an additional function ``ToC`` which generates a table of contents as a Python list when invoked like ``toc = fitz.Document(filename).ToC()``.  
After this, ``toc`` will be a list ``[[level, title, page], [...], ...]``, or an empty list if there is no outline.

# 2015-06-01: Status  
python-fitz 1.7 has functionally matured and now covers (alomost) everything available under 1.2. The only function missing as per today is text extraction from pages.
It is technically stable and can be readily be used.
Documentation is under construction. We hope to include a first version within a week. A fairly detailed tutorial page will be included in this first draft.

