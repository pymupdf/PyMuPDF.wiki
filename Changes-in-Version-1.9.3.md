# Changes Compared to PyMuPDF v1.9.2

This version is also based on MuPDF v1.9a. Changes compared to version 1.9.2:

* As a major enhancement, accessing annotations for display is now supported for all MuPDF supported document types. Annotations can be displayed (i.e. extracted as pixmaps), located on a page and many of their properties are being made available. We plan to extend this support in future releases in terms information breadth as well as supporting updating annotations.
* In addition to the document ``select()`` method, methods are now available that cover more elementary requirements for manipulating a PDF file:

    - ``copyPage()`` copies a page within a document.
    - ``movePage()`` is similar, except that the original is deleted.
    - ``deletePage()`` deletes a page
    - ``deletePageRange()`` deletes several pages

* ``getRotate()`` or ``setRotate()`` access or change a PDF page's rotation, respectively.
* Available but undocumented before, `IRect`, `Rect`, `Point` and `Matrix` support the ``len()`` method and their coordinate properties can be accessed (but not changed) via indices, e.g. ``IRect.x1 == IRect[2]``.
* For convenience, documents now support simple indexing: ``doc.loadPage(n) == doc[n]``. The index may however be in range ``-pageCount < n < pageCount``, such that ``doc[-1]`` is the last page of the document.
