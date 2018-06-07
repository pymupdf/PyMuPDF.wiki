Previous versions of PyMuPDF already contained ways to display and modify **existing** annotations. Version 1.13.7 now adds the capability to insert **new** annotations into PDF pages.
Currently, this support covers 10 annotation types: "Text" (= "sticky note"), FreeText, Line, Circle, Square, Polygon, PolyLine, StrikeOut, Underline and Highlight. Due to restrictions of the underlying C-library MuPDF, FreeText is restricted to plain ASCII (font "Helvetica", no characters beyond code point 127).

The new demoscript [annot-tests.py[(https://github.com/rk700/PyMuPDF/blob/master/demo/annot-tests.py) creates a page with all 10 annotation examples, which looks like so:

![annot-tests.png](https://github.com/rk700/PyMuPDF/blob/master/demo/annot-tests.png)

Note, how "FreeText" converts general unicode to ascii, whereas sticky note is capable of fully accepting that same text.