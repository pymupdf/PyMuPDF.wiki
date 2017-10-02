This is a subversion based on the same MuPDF v1.11 (April 2017).

* New class ``Shape``. It facilitates and extends the creation of image shapes on PDF pages. It contains multiple methods for creating elementary shapes like lines, rectangles or circles, which can be combined into more complex ones and be given common properties like line width or colors. Combined shapes are handled as a unit and e.g. be "morphed" together. The class can accumulate multiple complex shapes and put them all in the page's foreground or background - thus also reducing the number of updates to the page's ``/Contents`` object.

* All ``Page`` draw methods now use the new ``Shape`` class.

* Page text insertion methods ``insertText()`` and ``insertTextBox()`` now support morphing in addition to text rotation. We plan to port these methods to the ``Shape`` class in order to improve performance and to facilitate a more consistent programming style.

* A new ``Pixmap`` constructor allows creating pixmap copies with added alpha channel. A new method also allows directly manipulating alpha values.
