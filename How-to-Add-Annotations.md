Previous versions of PyMuPDF already contained ways to display and modify **existing** annotations.

Since v1.13.7, **new** annotations can be added to PDF pages.

Currently (v1.13.13), this support covers the following annotation types: 'Text' (= "sticky note"), 'FreeText', 'Line', 'Circle', 'Square', 'Polygon', 'PolyLine', 'StrikeOut', 'Underline', 'Highlight' and 'FileAttachment'. Due to restrictions of the underlying C-library MuPDF, FreeText is restricted to plain ASCII, font "Helvetica". Characters outside this range are replaced by "?".

Demoscript [new-annots.py](https://github.com/pymupdf/PyMuPDF-Utilities/blob/master/annotations/new-annots.py) creates a page with all supported annotation types, which looks like so: [new-annots-0.pdf](https://github.com/pymupdf/PyMuPDF-Utilities/blob/master/annotations/new-annots-0.pdf).

Note, how "FreeText" converts general unicode to ascii, whereas sticky note is capable of fully accepting that same text.

"FreeText" annotations, by the PDF books also support a **"callout"** variant, with an arrow pointing to some place. This is currently not supported by us, but may be implemented in a future version.

PyMuPDF now also fully supports setting the opacity of annotation types 'Line', 'Circle', 'Square', 'Polygon', and 'PolyLine'. Here is an example of three overlapping 'Circle' annotations with their opacity set to 0.5 (50%):

![opacity](https://github.com/JorjMcKie/PyMuPDF-Optional-Material/blob/master/docs/img-opacity.png)