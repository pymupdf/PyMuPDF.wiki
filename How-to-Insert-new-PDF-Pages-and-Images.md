# Inserting new Pages

Beginning with v1.11.0 PyMuPDF allows to insert new pages into (existing or new) PDFs. This works like so:

    doc = fitz.open("some.pdf")            # or a new PDF by fitz.open()
    doc.insertPage(n, text = "some text")  # insert a new page in front of page n
    doc.save(...)                          # save what we did

Insertion page number `n` is 0-based and means "insertion in front of this page". Insertion at end is achieved by `n = -1`.
Several parameters and options are available, like fontsize, Base14 fontname, page dimension, etc. If `text` is a string containing line breaks (`\n`) or a Python sequence, then several text lines are generated.

We have included a new demo program `text2pdf.py" that converts a text file to a new PDF using this feature. As usual with PyMuPDF: a **very** fast alternative to similar solutions.

# Inserting new Images

New images can now be put on PDF pages. Use this new method like so:

    doc = fitz.open("some.pdf")            # some existing PDF
    page = doc[n]                          # load page (0-based)
    rect = fitz.Rect(0, 0, 100, 100)       # where we want to put the image
    pix = fitz.Pixmap("some.image")        # any image file
    page.insertImage(rect, pixmap = pix)   # insert image
    doc.save(...)                          # save our deeds

The image will overlay what currently is there in the rectangle. Transparent images **are** supported and thus can be used for some kind of "watermarking" your PDF.

In order to put an identical thumbnail on each page, do this:

    for page in doc:
        page.insertImage(rect, pixmap = pix)

Potentially except for the first page, this is a very fast process. On my machine it took 6 seconds to stamp **all the 1'310 pages** of Adobe's PDF Reference Manual with a (relatively small) image.

# How to "censor" a PDF

I am not (quite) serious here ... but using this technique you can overlay certain text pieces with images as well:

    doc = fitz.open(...)
    for page in doc:
        rl = page.searchFor("nasty word", hit_max = nnn)
        for r in rl:
            page.insertImage(r, "black.jpg")
    doc.save("censored.pdf")

File "censored.pdf" will now have every (up to `nnn` per page) occurrence of "nasty word" overlaid with picture "black.jpg".

But note: the overlaid text is physically still there, and can be accessed e.g. via `page.getText()`.

You can also use this approach to emphasize text in a textmarker style:

Create a small image file that only contains pixels of one color to be used for textmarking, say "yellow.jpg". Then use it in a variation of the above:

    pix = fitz.Pixmap("yellow.jpg")          # arbitrary size
    for page in doc:
        rl = page.searchFor("interesting stuff", hit_max = ...)
        for r in rl:                         # every rectangle containing this text
            page.insertImage(r, pixmap = pix, overlay = False)
    doc.save(...)

All "interesting stuff" will now be textmarked yellow, i.e. show with a yellow background.
