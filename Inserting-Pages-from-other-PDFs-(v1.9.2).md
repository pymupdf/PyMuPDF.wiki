# Method insertPDF()

Method `fitz.Document.insertPDF()` allows you to insert page ranges from another PDF document. Usage looks like this:

    doc1 = fitz.open("file1.pdf") # must be a PDF
    doc2 = fitz.open("file2.pdf") # must be a PDF
    doc1.insertPDF(doc2,          # cannot be the same object as doc1
                   from_page=n,   # first page to be copied, defaults to 0
                   to_page=m,     # last page to be copied, defaults to len(doc2)-1
                   start_at=k,    # first page number in doc1, defaults to len(doc1)
                   rotate=deg,    # rotate copied pages by multiples of 90 degrees
                   links=True)    # also copy links of copied pages

Except `doc2`, all parameters are optional.
# Remarks

This makes available the MuPDF CLI tool ``mutool merge`` to Python. In technical PDF terms, for every page object, /Contents, /Resources, /MediaBox, /CropBox, /BleedBox, /TrimBox, /ArtBox, /Rotate, /UserUnit, /Annots are copied.

**Bookmarks / outlines** of doc2 are **not copied**. But the TOC structure of doc1 will be kept intact with the copy operation.

In PyMuPDF we have extended the copy scope in the following way:

1. **Annotations (and Links) are copied** if they point to pages in the copied range or to some outside resource.
1. Optionally rotate copied pages.
1. `doc1` and `doc2` must not be the same object, but may be the **same file** (opened twice under different objects)

Obviously, `from_page` may equal `to_page` - then only one page is copied (provided both are >= 0).

Less obvious: if you specify **from_page > to_page** (!), then the same range is copied, but **back to front**.

It is quite easy to restore tables of content (TOC) in the resulting PDF when concatenating complete files - see the example. For a more sophisticated solution look at **PDFjoiner.py** in the [examples](https://github.com/rk700/PyMuPDF/tree/master/examples) directory. It can join arbitrary PDF file ranges together with their respective TOC pieces.

# Examples

This will concatenate two PDFs, including their tables of content:

    len1 = len(doc1)                      # number of doc1 pages
    toc1 = doc1.getToC(simple = False)    # TOC of doc1
    toc2 = doc2.getToC(simple = False)    # TOC of doc2
    for bm in toc2:                       # bookmarks of doc2 ...
        bm[2] += len1                     # need increased page numbers
    toc = toc1 + toc2                     # concatenate TOC's
    doc1.insertPDF(doc2)                  # concatenate PDFs
    doc1.setToC(toc)                      # new TOC

Copy pages 10 to 20 from some PDF, but rotated and in reversed order **in front of doc1 pages**:

    doc1.insertPDF(doc2, from_page = 20, to_page = 10,
                   start_at = 0, rotate = -90)
