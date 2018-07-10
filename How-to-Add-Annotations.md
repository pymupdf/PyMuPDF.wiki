Previous versions of PyMuPDF already contained ways to display and modify **existing** annotations.

Since v1.13.7, **new** annotations can be added to PDF pages.

Currently (v1.13.13), this support covers the following annotation types: 'Text' (= "sticky note"), 'FreeText', 'Line', 'Circle', 'Square', 'Polygon', 'PolyLine', 'StrikeOut', 'Underline', 'Highlight' and 'FileAttachment'. Due to restrictions of the underlying C-library MuPDF, FreeText is restricted to plain ASCII, font "Helvetica". Characters outside this range are replaced by "?".

Demoscript [new-annots.py](https://github.com/rk700/PyMuPDF/blob/master/demo/new-annots.py) creates a page with all supported annotation types, which looks like so:

![new-annots.png](https://github.com/rk700/PyMuPDF/blob/master/demo/new-annots.png)

Note, how "FreeText" converts general unicode to ascii, whereas sticky note is capable of fully accepting that same text.

"FreeText" annotations by the books also support a "callout" variant, with an arrow pointing to some place. This is currently not supported, but may be implemented in a future version.

By the books, all annotations with "open-ended" lines allow adding line end symbols (like arrows, little squares, circles, etc.). This pertains to 'FreeText CallOut', 'Line' and 'PolyLine' annotations. We are currently not supporting this. Because of the considerable effort, there is no prediction if or when this may be implemented.