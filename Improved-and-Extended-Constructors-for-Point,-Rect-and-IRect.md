Objects of these classes can now be created more easily and intuitively. We have also added ``repr()`` methods to ease handling of such objects especially in interactive mode.

Please have a look at the following:

Point
=====

    Python 2.7.9 (default, Dec 10 2014, 12:24:55) [MSC v.1500 32 bit (Intel)] on win32
    Type "copyright", "credits" or "license()" for more information.
    >>> import fitz
    >>> point = fitz.Point(25, 30)
    >>> point
    fitz.Point(25.0, 30.0)
    >>>

IRect
=====

    Python 2.7.9 (default, Dec 10 2014, 12:24:55) [MSC v.1500 32 bit (Intel)] on win32
    Type "copyright", "credits" or "license()" for more information.
    >>> import fitz
    >>> irect = fitz.IRect(10, 10, 410, 610)
    >>> irect
    fitz.IRect(10, 10, 410, 610)
    >>> irect.height
    600
    >>> irect.width
    400
    >>>

Rect
====
Example 1
---------

    Python 2.7.9 (default, Dec 10 2014, 12:24:55) [MSC v.1500 32 bit (Intel)] on win32
    Type "copyright", "credits" or "license()" for more information.
    >>> import fitz
    >>> p1 = fitz.Point(10, 10)
    >>> p2 = fitz.Point(300, 450)
    >>> fitz.Rect(p1, p2)
    fitz.Rect(10.0, 10.0, 300.0, 450.0)
    >>> fitz.Rect(10, 10, 300, 450)
    fitz.Rect(10.0, 10.0, 300.0, 450.0)
    >>> fitz.Rect(p1, 300, 450)
    fitz.Rect(10.0, 10.0, 300.0, 450.0)
    >>> fitz.Rect(10, 10, p2)
    fitz.Rect(10.0, 10.0, 300.0, 450.0)
    >>>

Example 2
---------

    Python 3.5.1 (v3.5.1:37a07cee5969, Dec  6 2015, 01:54:25) [MSC v.1900 64 bit (AMD64)] on win32
    Type "copyright", "credits" or "license()" for more information.
    >>> import fitz
    >>> fitz.__doc__
    'PyMuPDF V. 1.9.0: the Python bindings for the MuPDF V. 1.9 library'
    >>> r = fitz.Rect(0.5, -0.01, 123.88, 455.123456)
    >>> r
    fitz.Rect(0.5, -0.009999999776482582, 123.87999725341797, 455.1234436035156)
    >>> r.round()
    fitz.IRect(0, -1, 124, 456)
    >>> 
