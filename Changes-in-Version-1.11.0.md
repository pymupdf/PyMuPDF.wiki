This version is based on MuPDF v1.11.

Because of (although minor) API changes a new PyMuPDF version was indeed required. But beyond the necessary changes we used the opportunity to also implement new features based on MuPDF extensions, in addition to straightening out some gaps detected in previous versions.

# Embedded File Support
This is a PDF feature (`/EmbeddedFiles`) since PDF-1.4, and now supported by MuPDF, too. It allows to use a PDF much like a ZIP archive: data or files of any format can be stored together with other PDF stuff in one PDF file. These data benefit from common handling as a PDF file (things like security, DRM, compression).

We have introduced the following in PyMuPDF (Document class):

* `embeddedFileCount`: a property (`int`) containing the number of embedded files.
* `embeddedFileInfo()`: retrieve meta information for an embedded file, identified by entry number or name.
* `embeddedFileGet()`: retrieve the data content of an embedded file (identified by number or name).
* `embeddedFileAdd()`: store new data based on a number of parameters.
* `embeddedFileDel()`: delete existing data from the `/EmebeddedFiles` storage.
* `embeddedFileSetInfo()`: change some meta information of an embedded file.

A handful of new example scripts demonstrate how to use these features.

# File Handling for File Attachment Annotations
For file attachment annots,

* basic information can be retrieved as a dictionary: `{"filename": ..., "size": ..., "length":...}` via method ``Annot.fileInfo()`` (`size` = original file size, `length` = compressed length),
* uncompressed file content can be retrieved via method ``fileGet()`` as a ``bytes`` object (``str`` in Python 2).
* file content can be replaced by method `fileUpd(buffer, filename = None)`. `buffer` is a bytes / bytearray object containing the new file content. `filename` is an optional string containing a new file name (documentary effect only).

# Infinite and Empty Rectangles
Other changes focus on a more logical and consequent handling of "non-regular" rectangles: empty and infinite ones.
We hope this is now more consistent and unambiguous than it was before.

Of course those special cases will always be exceptions (and of unclear practical use - at least IMHO), but MuPDF makes these distinctions, and therefore we have to, too. Major parts of these changes are purely in documentation, other pieces really just were not correct. Here are some examples:

* `Rect.round()`: this `IRect` containing `Rect` is **calculated incorrectly** by MuPDF if `Rect` is infinite. We healed this by first turning `Rect` into a finite rectangle. So our `IRect` result is always finite (and correct).
* `Rect.includePoint()`: this `Rect` is **calculated incorrectly** by MuPDF if `Rect` is infinite. Again we heal this by first making `Rect` finite and then including the `Point`. So the outcome always is a finite rectangle.
* `Rect.transform()`: we have clarified our **documentation** to state that in case of an infinite rectangle this method is a no-operation.
* `Rect.normalize()`: we introduced this new method to make a rectangle finite (no-op if it already was). Same method exists for `IRect`.
* `isEmpty` and `isInfinite`: are new properties to help check respective characteristics of `Rect` and `IRect` rectangles.

# Extending Algebra for Geometry Objects
A handful of related changes extends other aspects of "geometry" objects:

* `Point`, `IRect`, `Rect` and `Matrix` objects can now be created by supplying Python sequences (containing the right number of elements of course). A `Matrix` can now also be created by spelling out all of its 6 components.
* The above objects already support constructors that copy existing objects, like e.g. `new = fitz.Rect(old)`. In all these cases this now also works with the unary operator `+`: `new = +old` will do the same thing. To e.g. create a transformed rectangle copy `tr` leaving the original `ur` intact, do this: `tr = (+ur).transform(matrix)`.
* For all of the four above classes you can always formulate `if x in OBJ: ...`. If `x` is a number it will be checked to be one of the (2, 4 or 6) components. If `x` is a `Point`, `Rect` or `IRect`, then `OBJ` must be a `Rect` or `IRect`, and their `contains()` method is used.