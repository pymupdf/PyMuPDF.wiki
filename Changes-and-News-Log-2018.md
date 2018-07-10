Here we maintain a log of improvements and other general news. Each entry will receive the date and a short description as a headline, followed by some explanatory text. Please also have a look at the Wiki pages for version-specific changes. From time to time we will delete older entries. Entry order is last date first.

# 2018-07-10 Uploaded v1.13.13
Has more improvements for annotations and fixes, including file attachment support and render capability for new annotations.

# 2018-05-03 Conversion to PDF
In v1.13.3 the new `Document.convertToPDF()` method allows creating a PDF version of the current document. Any MuPDF supported document type is possible. The method's output is a `bytes` object. This memory area can then be used to create a new PDF document, be written out to disk, etc. Can be an attractive way to convert XPS, EPUB, CBZ, FB2 documents or SVG and raster images to PDF.

# 2018-05-02 New Features: Filetype Flexibility and PDF Fields
* An additional parameter in document creation (i.e. open) allows enforcing the filetype
* PDF form fields can now be displayed: detect a form PDF and show field type, names and content.

# 2018-04-23 Published PyMuPDF v1.13.0
This a release with minor enhancements and several bug fixes. As per this writing, Windows and Linux wheels have been successfully created. Mac OSX generation is still having some issues setting up the Travis environment.

# 2018-03-22 Add Wheel Generation
Windows wheels have been available for quite some time. Starting today, we are also offering [wheels](https://github.com/rk700/PyMuPDF/releases) for Mac OS and Linux, that cover a hopefully wide range of Python versions on these platforms. We are using [Travis CI](https://travis-ci.org/) for this purpose. This is a significant improvement: many thanks to our user @jbarlow83, who contributed this! Please read [this](https://github.com/rk700/PyMuPDF/wiki/Python-Wheels) for more background.


# 2018-03-01 Remove Useless Returncode Zero
Apart from minor bugfixes, version 1.12.3 no longer returns 0 if this just indicates successful execution. Instead `None` is returned. So your interactive sessions should no longer be bloated with a `0` response after e.g. saving a pixmap or a document.

# 2018-01-09 More PDF Handling Features
Starting with version 1.12.2, significant improvements for handling PDF documents are available: the new `Page` method `showPDFpage()` can now be used to create "2-up, 4-up, ... n-up" copies of a file, showing multiple input pages on one output page. Another option is to split-up ("posterize") input pages in any desired fashion. See scripts [4-up.py](https://github.com/rk700/PyMuPDF/blob/master/examples/4-up.py) and [posterize.py](https://github.com/rk700/PyMuPDF/blob/master/examples/posterize.py) for details.


# 2018-01-06 New Vector Image Capabilities
We have extended version 1.12.1 to provide vector image support: `Page.showPDFpage` shows a vector image of a page from another PDF, and `Page.getSVGimage` retrieves the page image in SVG format.