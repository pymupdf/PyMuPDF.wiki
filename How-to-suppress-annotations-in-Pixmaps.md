Ever wanted to create a pixmap from your PDF page **without** also showing the annotations on it?

**Note: This snippet further down is no longer required if you use v1.16.0 or higher.**
**You can instead directly tell the pixmap method to omit annotations:**
```python
pix = page.getPixmap(..., annots=False)
```
This obviously is also a lot faster than the following.


For **versions earlier than 1.16** use this script (taken from [utilities](https://github.com/JorjMcKie/PyMuPDF-Utilities/blob/master/show-no-annots.py)).

```python
import fitz
def no_annots_pix(src, page, alpha = False):
    r = page.rect                      # page rectangle
    doc = fitz.open()                  # temporary pdf
    # temp. page with same dimensions
    p1 = doc.newPage(width = r.width, height=r.height)
    p1.showPDFpage(r, src, page.number) # show orig. page
    return p1.getPixmap(alpha = alpha) # temp page shows no annots!

src = fitz.open("some.pdf")            # a PDF
p1 = src[n]                            # the page 
pix1 = p1.getPixmap(alpha = False)     # complete pixmap
pix1.writePNG("with-annots.png")       # save page pixmap

pix2 = no_annots_pix(src, p1)          # get pixmap w/o annots
pix2.writePNG("w-o-annots.png")        # save page pixmap
```
