# Changes Compared to PyMuPDF v1.9.2

This version is based on MuPDF v1.10a which was published on 2016-11-28. Changes and new features are in part already contained in v1.9.3, which can be accessed as a separate branch (only - not as a release). Version 1.9.3 is stable and based on the previous MuPDF v1.9a - and therefore an option if you do not or cannot upgrade your MuPDF to v1.10a.

Changes compared to version 1.9.2:

* As a major enhancement, annotations are now supported for all MuPDF-supported document types. Annotations can be displayed (i.e. extracted as pixmaps), located on a page and many of their properties are being made accessable. Several annotation properties can also be changed - and PDF annotations can be deleted ... Annotation creation may be included in some future release.
* In addition to the document ``select()`` method, methods are now available that cover more elementary requirements for manipulating PDF files:

    - ``copyPage()`` copies a page within a document.
    - ``movePage()`` is similar, except that the original is deleted.
    - ``deletePage()`` deletes a page
    - ``deletePageRange()`` deletes several pages

* New method ``write()`` in ``Document`` class allows saving ("writing") PDF files to memory (bytearray) instead of to disk. In this way, the PDF can be re-used as input by other software without dealing with intermediate files.
* ``rotation`` or ``setRotation()`` access or change a PDF page's rotation, respectively.
* Available but undocumented before, `IRect`, `Rect`, `Point` and `Matrix` support the ``len()`` method and their coordinate properties can be accessed via indices, e.g. ``IRect.x1 == IRect[2]`` and ``IRect[3] = 12`` means ``IRect.y1 = 12``.
* For convenience, documents now support simple indexing: ``doc.loadPage(n) == doc[n]``. Method ``loadPage()`` now supports negative page numbers without restriction. The only remaining condition is ``n < pageCount``. If ``n`` is some positive integer, ``loadPage(-n)`` (equals ``doc[-n]``) will load page ``(-n) % pageCount``. ``doc[-1]`` loads the last page of a document.
* Transparency (alpha) bytes are now optional in pixmaps. Not opting for transparency can lead to significantly reduced memory requirements when dealing with images. We have extended the ``Pixmap`` and ``Colorspace`` classes to enable accessing the new information.
* ``TextPage`` and ``DisplayList`` constructors now require the page's rectangle (mediabox). Anyone using these rather low-level components will have to change code.
* Generating PyMuPDF v1.10.0 will now lead to significantly smaller binaries: expect a reduction of 50%. This shows in the optional material [repo](https://github.com/JorjMcKie/PyMuPDF-optional-material/tree/1.10.0) (pre-generated binaries for Windows): the binaries are now 4.7 MB compared to 9.5 MB before.
* Fixed a bug that could lead to an uncaught exception when using ``Document.select()`` for a document without outline root object.
* ``Page``, ``Pixmap``, ``Rect`` and ``IRect`` classes now have properties that contain their relevant rectangles: ``Pixmap.irect`` is the pixmap's bbox, ``Page.bound()`` equals ``Page.rect``, ``Rect.round()`` is now also available as ``Rect.irect``, and ``IRect.rect`` is the ``Rect``-version of the bbox.