# Changes Compared to PyMuPDF v1.9.1

* ``fitz.open()`` now accepts all of the formats ``open()``, ``open(filename)``, ``open(filename, None)``, ``open(filetype, stream)``. Type of memory area ``stream`` may be ``str`` (Python 2), ``bytes`` (Python 3) or ``bytearray`` (Python 2 and 3). Thus, ``stream = open("file.pdf", "rb").read()`` may be used directly, without first converting it to ``bytearray``.
* Pixmap constructor ``fitz.Pixmap(stream)`` has been similarly extended: you can directly use ``stream = open("image.xxx", "rb").read()`` in Python 3 for any supported image file. In Python 2 you must still use ``bytearray(stream)``, because the types of ``bytes`` and ``str`` are the same.
* New method ``Document.insertPDF()`` (PDFs only) inserts a range of pages from another PDF.
* Document class now supports the ``len()`` method: ``len(doc) == doc.pageCount``.
* A new empty PDF document can now be created by ``doc = fitz.open()``.

