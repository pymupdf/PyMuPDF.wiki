Here we maintain a log of improvements and other general news. Each entry will receive the date and a short description as a headline, followed by some explanatory text. Please also have a look at the Wiki pages for version-specific changes. From time to time we will delete older entries. Entry order is last date first.

# 2018-01-09 More PDF Handling Features
Starting with version 1.12.2, significant improvements for handling PDF documents are available: the new `Page` method `showPDFpage()` can now be used to create "2-up, 4-up, ... n-up" copies of a file, showing multiple input pages on one output page. Another option is to split-up ("posterize") input pages in any desired fashion. See scripts [4-up.py](https://github.com/rk700/PyMuPDF/blob/master/examples/4-up.py) and [posterize.py](https://github.com/rk700/PyMuPDF/blob/master/examples/posterize.py) for details.


# 2018-01-06 New Vector Image Capabilities
We have extended version 1.12.1 to provide vector image support: `Page.showPDFpage` shows a vector image of a page from another PDF, and `Page.getSVGimage` retrieves the page image in SVG format.