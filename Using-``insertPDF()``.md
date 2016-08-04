Method `fitz.Document.insertPDF()` allows you to insert pages from another PDF document. Usage looks like this:

    doc1 = fitz.open("file1.pdf")     # must be a PDF
    doc2 = fitz.open("file2.pdf")     # must be a PDF
    doc1.insertPDF(doc2,
                   from_page=n,       # first page to copied, defaults to 0
                   to_page=m,         # last page to be copied, defaults to doc2.pageCount-1
                   start_at=k,        # first page number in doc1
                   rotate=deg,        # rotate copied pages by multiples of 90 degrees
                   links=True)        # also copy links of copied pages

