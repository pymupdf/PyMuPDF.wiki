New methods in v1.9.2 allow you to extract and save all images from a PDF on a page-by-page basis with this little script. Note that all non-CMYK-images will be saved as PNG files. In case of CMYK, the PAM format is used.

    doc = fitz.open("file.pdf")
    for i in range(len(doc)):
        for img in doc.getPageImageList(i):
            xref = img[0]
            pix = fitz.Pixmap(doc, xref)
            if pix.n < 5:       # this is GRAY or RGB
                pix.writeImage("p%s-%s.png" % (i, xref), output = "png")
            else:               # this is CMYK
                pix.writeImage("p%s-%s.pam" % (i, xref), output = "pam")
            pix = None

If you dislike PAM files (they are practically unsupported under Windows), use this instead:

    doc = fitz.open("file.pdf")
    for i in range(len(doc)):
        for img in doc.getPageImageList(i):
            xref = img[0]
            pix = fitz.Pixmap(doc, xref)
            if pix.n < 5:       # this is GRAY or RGB
                pix.writePNG("p%s-%s.png" % (i, xref))
            else:               # this is CMYK
                pix0 = fitz.Pixmap(fitz.csRGB, pix)
                pix0.writePNG("p%s-%s.png" % (i, xref))
                pix0 = None
            pix = None

In this version, any CMYK pixmap is converted to an RGB one. As a result, only PNG files will be produced.

The script runs very fast: it takes less than **2 seconds** to extract the **180 images** of Adobe's manual on a fast desktop PC. As a reminder: this is a PDF with 1310 pages, 30 MB size and over 330,000 PDF objects.

The script is also contained in the [demo](https://github.com/rk700/PyMuPDF/tree/master/demo) directory, together with another version that will extract **all images** from a PDF - whether they are page-referenced or not.