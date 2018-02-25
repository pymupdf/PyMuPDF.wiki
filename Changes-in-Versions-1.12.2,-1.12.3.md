These are extentsions to version 1.12.1.

* Many functions now return `None` instead of 0, if this result had no other meaning than just indicating successful execution (`Document.close()`, `Document.save()`, `Document.select()`, `Pixmap.writePNG()` and many others). This should keep output to interactive sessions free from useless garble.
* Method Page.showPDFpage() now accepts the new clip argument. This specifies an area of the source page to which the display should be restricted.
* New Page.CropBox and Page.MediaBox have been included for convenience.
