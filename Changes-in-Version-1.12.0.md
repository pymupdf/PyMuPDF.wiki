This version is based on and requires MuPDF v1.12.0. The new MuPDF version contains quite a number of changes - most of them around text extraction. Some of these changes impact the programmer's API.

* Methods `Outline.saveText` and `Outline.saveXML` have been deleted without replacement. You probably have not used them much anyway. But if you are looking for a replacement: the output of `Document.getToC` can easily be used to produce something equivalent.

* Class `TextSheet` does no longer exist.

* Text "spans", one of the hierarchy levels on text pages, no longer contain positioning information (i.e. no "bbox" key). Instead, spans now provide the font information for its text. This impacts our JSON output variant.

* HTML output has improved very much: it now creates valid documents which can be displayed by browsers to produce a similar view as the original document.

* There is a new output format XHTML, which provides text and images in a browser-readable format. The difference to HTML output is, that no effort is made to reproduce the original layout.

* All output formats of method `Page.getText` now support creating complete, valid documents, by wrapping them with appropriate header and trailer information.