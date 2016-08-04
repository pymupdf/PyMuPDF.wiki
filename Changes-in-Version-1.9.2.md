# Changes Compared to PyMuPDF v1.9.1

* ``fitz.open()`` now accepts all of the formats ``open(filename)``, ``open(filename, None)``, ``open(filetype, stream)``. Type of memory area ``stream`` may be ``str`` (Python 2), ``bytes`` (Python 3) or ``bytearray`` (Python 2 and 3). Thus, ``stream = open("file.pdf", "rb").read()`` may be used directly without first converting it to ``bytearray``.

* New method ``Document.insertPDF()`` (PDFs only) inserts a range of pages of another PDF.
