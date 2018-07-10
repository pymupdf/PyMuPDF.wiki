This version is based on MuPDF v1.13.0, which is "primarily a bug fix release".

In PyMuPDF, we have introduced the following changes and new features.

# Changes in Version 1.13.13
This patch version contains several improvements for embedded files and file attachment annotations.

* **Added** `Document.embeddedFileUpd` which allows changing **file content and metadata** of an embedded file. It supersedes the old method `Document.embeddedFileSetInfo` (which will be deleted in a future version). Content is automatically compressed and metadata may be unicode.
* **Changed** `Document.embeddedFileAdd` to now automatically compress file content. Accompanying metadata can now be unicode (had to be ASCII in the past).
* **Changed** `Document.embeddedFileDel` to now automatically delete **all entries** having the supplied identifying name. The return code is now an integer count of the removed entries (was ``None`` previously).
* **Changed** embedded file methods to now also accept or show the PDF unicode filename as additional parameter ``ufilename``.
* **Added** `Page.addFileAnnot` which adds a new file attachment annotation.
* **Changed** `Annot.fileUpd` (file attachment annot) to now also accept the PDF unicode ``ufilename`` parameter. The description parameter ``desc`` correctly works with unicode. Furthermore, **all** parameters are optional, so metadata may be changed without also replacing the file content.
* **Changed** `Annot.fileInfo` (file attachment annot) to now also show the PDF unicode filename as parameter ``ufilename``.
* **Fixed** issue #180 ("page.getText(output='dict') return invalid bbox") to now also work for vertical text.
* **Fixed** issue #185 ("Can't render the annotations created by PyMuPDF"). The issue's cause was the minimalistic MuPDF approach when creating annotations. Several annotation types have no ``/AP`` ("appearance") object when created by MuPDF functions. MuPDF, SumatraPDF and hence also PyMuPDF cannot render annotations without such an object. This fix now ensures, that an appearance object is always created together with the annotation itself. We still do not support line end styles.

# Changes in Version 1.13.12
* **Fixed** issue #180 ("page.getText(output='dict') return invalid bbox"). Note that this is a circumvention of an MuPDF error, which generates zero-height character rectangles in some cases. When this happens, this fix ensures a bbox height of at least fontsize.
* **Changed** for ListBox and ComboBox widgets, the attribute list of selectable values has been renamed to `Widget.choice_values`.
* **Changed** when adding widgets, any missing of the :ref:`Base-14-Fonts` is automatically added to the PDF. Widget text fonts can now also be chosen from existing widget fonts. Any specified field values are now honored and lead to a field with a preset value.
* **Added** `Annot.updateWidget` which allows changing existing form fields - including the field value.

# Changes up to and including v1.13.11
* **Added** a new class `Widget`, which covers the special functionality of widget annotations (form fields)
* **Added** functions to add new annotations, including PDF form fields. The supported annotation types include rectangle, circle, sticky note, free text, highlight, underline, strike-out, line, polyline, polygon and widget annotations. We currently have no plans to support stamp annotations, but file attachments, and may be ink annotations may follow in the near future.
* **Fixed** several issues in patch versions v1.13.6 through v1.13.10

# Changes in v1.13.5
* New low-level method `Page._setContent(xref)` defines an object given by its xref to serve as the ``/Contents`` object of the page. This is a fast and efficient way to combine several such objects without using the more resource consuming cleaning functions.
* Changed and extended PDF form field support: the attribute `Annot.widget_text` has been **renamed** to `Annot.widget_value`. Values of all form field types (except signatures) are now supported. A new attribute `Annot.widget_choices` contains the possible values of listboxes or comboboxes. All these attributes now show `None` if no value is present.

Have a look at demo script [list-fields.py](https://github.com/rk700/PyMuPDF/blob/master/demo/list-fields.py).


# Changes in v1.13.4
* Method `convertToPDF()` now allows selecting page ranges for the conversion. Pages can also be rotated and the page sequence can be reversed. Trying to convert a document which is already PDF leads to an exception.

# Changes in v1.13.3
* New `Document` method `convertToPDF()` converts **any MuPDF-supported document** to a PDF file in memory - much like the `write()` method does. This area (a `bytes` object) can be used to create a PDF document or directly be saved to disk as required. While this feature works very well for image and XPS files, SVG vector images do have some gaps or issues. Nevertheless: If you look for a good XPS-to-PDF conversion tool (or CBZ, FB2, EPUB ...), consider this method. Technically it is a port of the MuPDF CLI `mutool convert -o output.pdf some.file`. 

# Changes in v1.13.2
* Providing initial support of **Form PDF** fields:
    - New document attribute `isFormPDF`: this is `True` if an object `/AcroForm` is found in the PDF
    - Form fields are special annotations, showing up as `Annotation.type = (19, 'Widget')`. We have added 3 new attributes to the `Annotation` class: `widget_type`, `widget_name`, and `widget_text`. By scanning through a page's annotations, form fields can thus be found, and their type, name and content (for text type widgets only) be inspected. Look at the new demo [check-fields.py](https://github.com/rk700/PyMuPDF/blob/master/demo/check-fields.py) to see how this works.

# New or Changed in v1.13.1

* Introduced a new option, resp. method for outputting a page's content: `Page.getText('dict')`, resp. `TextPage.extractDICT()` directly return a Python dictionary - behaving exactly like the combined `json.loads(page.getText('json'))`. Thus the deserialization by JSON is obsolete. Furthermore, images from the page are extracted directly in their binary format - **not base64-encoded**, making obsolete this extra step also. As part of this, image blocks in the dictionary now contain the key `"ext"`, whose value is a suitable file extension for the image. The key `"imgtype"` has been deleted - it was informational only and had no relation to the actual image format.

# New or Changed in v1.13.0
* `Document` construction is now more flexible: the new `filetype` parameter allows setting the document type. If specified, any extension in the filename will be ignored. More completely addresses issue #156. As part of this, the documentation has been reworked.

* Changes to `Pixmap` constructors:
    - Colorspace conversion no longer allows dropping the alpha channel: source and target **alpha will now always be the same**. We have seen exceptions and even interpreter crashes when using `alpha = 0`, so we deleted this parameter.
    - As a replacement, the simple pixmap copy lets you choose the target alpha: `pix_new = fitz.Pixmap(pix_old, alpha)`.

* `Document.save` again offers the full garbage collection range 0 thru 4. Because of a bug in XREF maintenance, we had to temporarily enforce `garbage > 1`. Now completely resolves issue #148.

* `Document.save` now offers to "prettify" PDF source via an additional argument.
* `Page.insertImage` now has the additional `stream` -parameter for specifying a memory area holding an image.

* Issue with garbled PNGs on Linux systems has been resolved ("Problem writing PNG" #133).

