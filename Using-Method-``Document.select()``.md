Since V 1.9.0, the Document class has a new method, ``select([...])``. The only parameter is a list of pages (given by zero-based integers), that should be selected.

A successfull execution of the method (return code not negative) will alter the document representation in memory. This means for example, after ``select([0])``, only the first page will be left over, everything else will have gone, ``pageCount`` will be 1, and so on. If you now save the document by ``save(...)``, you will have a new 1-page PDF reflecting what has happened.

Interesting to note, that all links, bookmarks and annotations will be preserved, if they do not point to pages which are no longer there.

How can this method be used?

If you know how to manipulate Python lists, and especially the list of all pages of a PDF document ``l = list(range(doc.pageCount))``, you are only limited by your phantasy. You can for example

* Delete pages containing no text or a specific text
* Only include odd / even pages, e.g. to support double sided printing on some printer hardware
* Re-arrange pages, e.g. the whole document from back to front: take ``l = list(range(doc.pageCount-1, -1, -1))`` as the list to be ``selected``.
* "Concatenate" a document with itself by specifying ``l + l`` as the list of pages to be taken
* ``doc.select([1,1,1,5,5,5,9,9,9])`` will do what it looks like: create a 9-page document of 3 times 3 equal pages
* Take the first / last 10 pages: ``l = list(range(10))``, ``l = list(range(doc.pageCount - 10, doc.pageCount))``, respectively.
* etc.

You can apply several such selects in a row. After each one, the document structure will get updated (doc.loadPage will stay current, etc.).

Momentarily, the original PDF content is no longer accessible. You first have to do a ``doc.close()`` followed by a ``fitz.open(...)`` of the original.

When you are finished and want to save your work by issuing ``doc.save(...)`` be sure to include the ``garbage=3`` option. This will reduce the file size after significant amounts of page deletions.