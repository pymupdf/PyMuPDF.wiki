Since generation date 2017-06-20 several new drawing methods are available for PDF pages:

* `drawLine()` connects to points with a line.
* `drawCircle()` draws a regular circle given its center and its radius.
* `drawOval()` draws an ellipse given the rectangle containing it. For a square, a regular circle is drawn.
* `drawPolyline()` draws several line segments for a sequence of points.

All draw methods accept color, width, dashing and overlay parameters. Except for `drawLine()` a fill color can also be specified.

A fairly complete demonstration is contained in `caustic.py`, which creates the following drawing of a caustic:
![caustic in your morning coffee](https://github.com/rk700/PyMuPDF/blob/master/demo/caustic.png)