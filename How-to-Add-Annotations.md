Previous versions of PyMuPDF already contained ways to display and modify **existing** annotations.

Since v1.13.7, **new** annotations can be added to PDF pages.

Currently (v1.13.13), this support covers the following annotation types: 'Text' (= "sticky note"), 'FreeText', 'Line', 'Circle', 'Square', 'Polygon', 'PolyLine', 'StrikeOut', 'Underline', 'Highlight', 'Redaction' and 'FileAttachment'.

Demoscript [new-annots.py](https://github.com/pymupdf/PyMuPDF-Utilities/blob/master/annotations/new-annots.py) creates a page with all supported annotation types, which looks like so: [new-annots-0.pdf](https://github.com/pymupdf/PyMuPDF-Utilities/blob/master/annotations/new-annots-0.pdf).

"FreeText" annotations, by the PDF books also support a **"callout"** variant, with an arrow pointing to some place. This is currently not supported by us, but may be implemented in a future version.
For 'FreeText', multiple languages are now also supported: Japanese, Chinese and Korean. See this [script](https://github.com/pymupdf/PyMuPDF-Utilities/blob/master/annotations/freetext-annot-lang.py) and its [result](https://github.com/pymupdf/PyMuPDF-Utilities/blob/master/annotations/freetext-annot-lang.pdf).

PyMuPDF now also fully supports setting the opacity of annotation types 'Line', 'Circle', 'Square', 'Polygon', and 'PolyLine'. Here is an example [script](https://github.com/pymupdf/PyMuPDF-Utilities/blob/master/annotations/opacity.py) and its [result](https://github.com/pymupdf/PyMuPDF-Utilities/blob/master/annotations/opacity.pdf).