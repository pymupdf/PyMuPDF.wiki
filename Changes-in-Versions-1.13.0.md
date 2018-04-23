This version is based on MuPDF v1.13.0, which is "primarily a bug fix release".

In PyMuPDF, we are also doing some bug fixes while introducing minor enhancements. There only very minimal changes to the user's API.

* `Document` construction is now more flexible: the new `filetype` parameter allows setting the document type. If specified, any extension in the filename will be ignored. More completely addresses issue #156. As part of this, the documentation has been reworked.

* Changes to `Pixmap` constructors:
    - Colorspace conversion no longer allows dropping the alpha channel: source and target **alpha will now always be the same**. We have seen exceptions and even interpreter crashes when using `alpha = 0`, so we deleted this parameter.
    - As a replacement, the simple pixmap copy lets you choose the target alpha: `pix_new = fitz.Pixmap(pix_old, alpha)`.

* `Document.save` again offers the full garbage collection range 0 thru 4. Because of a bug in XREF maintenance, we had to temporarily enforce `garbage > 1`. Now completely resolves issue #148.

* `Document.save` now offers to "prettify" PDF source via an additional argument.
* `Page.insertImage` now has the additional `stream` -parameter for specifying a memory area holding an image.

* Issue with garbled PNGs on Linux systems has been resolved ("Problem writing PNG" #133).

