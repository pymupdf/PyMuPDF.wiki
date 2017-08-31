This is a subversion based on the same MuPDF v1.11 (April 2017).

What has already been started in the previous PyMuPDF v1.11.0, has now been considerably extended in this subversion:

A large range of drawing primitives has been added to feature new ways of creating PDF content.

Probably the most significant part is the new class `Shape`. It allows the composition of new compound shapes out of shape primitives (like lines, curves, rectangles etc.). Compound shapes behave like a single shape in terms of colors, borders, dashes or morphing.

* `Shape`: represents a set of shapes for a PDF page, created by `img = page.newShape()`.
* `Shape` methods: all drawing primitives are created by some `draw*()` method, e.g. `drawCircle(center, rad)` draws a circle of radius `rad` around a point `center`.
* `finish()`: a set of drawing primitives can be combined ("finished") into one compound shape with common colors, dashing, line width and other properties. Such a shape can also be "morphed" as a whole (includes scaling, rotation, flipping and skewing).
* `commit()`: this "closes" a set of finished compound shapes and commits the respective PDF operator statements to the page's `/Contents` object.