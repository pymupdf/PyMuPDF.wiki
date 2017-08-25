# Since generation date 2017-06-20 several new drawing methods are available for PDF pages

* `drawLine()` connects two points with a line.
* `drawCircle()` draws a regular circle given its center and its radius.
* `drawOval()` draws an ellipse given the rectangle containing it. For a square, a regular circle is drawn.
* `drawPolyline()` draws several line segments connecting a sequence of points.

All draw methods accept color, width, dashing and overlay parameters. Except for `drawLine()` a fill color can also be specified.

A fairly complete demonstration is contained in `caustic.py`, which creates the following drawing of a caustic:
![caustic in your morning coffee](https://github.com/rk700/PyMuPDF/blob/master/demo/caustic.png)

If you would like to see all pre-installed colors, have a look at this [PDF.](https://github.com/rk700/PyMuPDF/tree/master/examples/colordbHSV.pdf)

# With generation date 2017-07-05 new draw methods have been added

* `drawCurve()` draws a (cubic) Bézier curve given only 3 `Point` objects. This method can be used to easily draw circle segments with minimal information. For example: you only need to supply 3 rectangle corners, and a quarter ellipse curve segment will be drawn. The required two additional control points of such a curve are automatically generated. The type of curve generated with this function always has a constant curvature sign.

* `drawBezier()` draws a general cubic Bézier curve given 4 `Point` objects.

We have provided two demo scripts for these methods, `spumoni.py` and `pencil.py`. Both are re-implementations of what ReportLab users will recall from their User Manual.

`spumoni.py` produces this (ugly) picture almost exactly equal to page 26 of the aforementioned manual:

![SPUMONI](https://github.com/rk700/PyMuPDF/blob/master/demo/spumoni.png)

`pencil.py` produces a (not so ugly) image of a little pencil (ReportLab page 39). We have put it in a function which allow producing scaled and left-right-flipped versions of the pencil image. It can indeed be used by people who want to create PDF documents similar to the ReportLab User Guide:

![pencil](https://github.com/rk700/PyMuPDF/blob/master/demo/pencil.png)

# Pie Charts since generation date 2017-07-08

Method `Page.drawSector()` draws a circular sector on a PDF page. Input arguments are the circle center, one of the arc's end points, and an angle. Return value is the other end point of the arc. Look at new demo scripts `piechart1.py` and `piechart2.py` to see how little is required to create this:

![circular chart](https://github.com/rk700/PyMuPDF/blob/master/demo/piechart1.png)

or this:

![semi-circular chart](https://github.com/rk700/PyMuPDF/blob/master/demo/piechart2.png)