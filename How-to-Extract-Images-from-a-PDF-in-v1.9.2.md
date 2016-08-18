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