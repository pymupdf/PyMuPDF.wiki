The Document class has received two new convenience methods, ``getPagePixmap()`` and ``getPageText()``. Both methods provide functionality implemented already elsewhere in PyMuPDF. They have been introduced to simplify standard PyMuPDF tasks.

To retrieve text and / or images from PDF pages, you only need the page number to do the following:

    doc = fitz.Document("<some.supported.file>")
    for i in range(doc.numPages):
        text = doc.getPageText(i, output="text")
        # do some meaningfull stuff here
        ...

        pix = doc.getPagePixmap(i, matrix=m, colorspace="rgb")
        # do even more good things here
        ...

Simple, isn't it?