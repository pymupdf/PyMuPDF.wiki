This shows new `Page` methods at work that maintain a PDF page's set of links.

Background
-----------
Links are pointers to some other places including things like
1. other locations in the same document
2. locations in another PDF file
3. other general files (executed on hot area clicks)
4. internet addresses (accessed on hot area clicks)

Links of a page can usually be recognized by changes of the cursor appearance - from an arrow to a pointing hand. The spot where this happens is often called "hot area". It is a rectangular area surrounding e.g. a text or an image.

Implementation in PyMuPDF / MuPDF
----------------------------------
As always when dealing with document changes, these methods are restricted to PDF files.

MuPDF handles link annotations differently from other annotation types. Because of its technical implications we have decided to also let PyMuPDF handle links in a different way. The implementation works as follows:

* there are three methods dealing with links: `insertLink()`, `deleteLink()` and `updateLink()`.
* each method accepts one parameter, which is a dictionary of values describing the link destination.
* The dictionary has the same format as the entries of `getLinks()` and the fourth component of entries in `getToC(simple = False)`. It contains almost the same information as the `linkDest`object - only in a more readable and desambiguised format.

Example Session
----------------

    >>> import fitz
    >>> doc = fitz.open("pymupdf.pdf")
    >>> page = doc[6]                   # this page contains 4 links
    >>> lnks = page.getLinks()
    >>> for l in lnks:
            print(l)
    {'kind': 2, 'xref': 864, 'id': 2044809374352, 'from': fitz.Rect(249.71400451660156, 142.31201171875,
    295.9419860839844, 154.06298828125), 'type': 'uri', 'uri': 'https://github.com/rk700/PyMuPDF'}
    {'kind': 2, 'xref': 1090, 'id': 2044810421864, 'from': fitz.Rect(255.62600708007812, 257.48101806640625,
    301.85400390625, 269.23101806640625), 'type': 'uri',
    'uri': 'https://github.com/JorjMcKie/PyMuPDF-optional-material'}
    {'kind': 2, 'xref': 978, 'id': 2044810421920, 'from': fitz.Rect(183.56199645996094, 325.22698974609375,
    206.7729949951172, 336.97698974609375), 'type': 'uri',
    'uri': 'https://pypi.python.org/pypi?:action=display&name=PyMuPDF&version=1.10.0'}
    {'kind': 2, 'xref': 1059, 'id': 2044810421976, 'from': fitz.Rect(383.5790100097656, 526.2109985351562,
    430.5820007324219, 537.9609985351562), 'type': 'uri', 'uri': 'https://en.wikipedia.org/wiki/MuPDF'}
    >>> 
    >>> #-------------------------------------------------------------------------------------------------
    >>> # delete last link on page
    >>> #-------------------------------------------------------------------------------------------------
    >>> l = lnks[-1]
    >>> page.deleteLink(l)
    >>> # retrieve all links again to show it is gone
    >>> for l in page.getLinks():
	    print(l)
    {'kind': 2, 'xref': 864, 'id': 2044810264928, 'from': fitz.Rect(249.71400451660156, 142.31201171875,
    295.9419860839844, 154.06298828125), 'type': 'uri', 'uri': 'https://github.com/rk700/PyMuPDF'}
    {'kind': 2, 'xref': 1090, 'id': 2044810421808, 'from': fitz.Rect(255.62600708007812, 257.48101806640625,
    301.85400390625, 269.23101806640625), 'type': 'uri',
    'uri': 'https://github.com/JorjMcKie/PyMuPDF-optional-material'}
    {'kind': 2, 'xref': 978, 'id': 2044810423488, 'from': fitz.Rect(183.56199645996094, 325.22698974609375,
    206.7729949951172, 336.97698974609375), 'type': 'uri',
    'uri': 'https://pypi.python.org/pypi?:action=display&name=PyMuPDF&version=1.10.0'}
    >>>
    >>> #-------------------------------------------------------------------------------------------------
    >>> # now change first link to point to somewhere on page 1 of same file
    >>> #-------------------------------------------------------------------------------------------------
    >>> l = lnks[0]
    >>> l["kind"] = fitz.LINK_GOTO
    >>> l["page"] = 1
    >>> l["to"] = fitz.Point(100, 200)
    >>> page.updateLink(l)
    >>> # again demonstrate what happened
    >>> for l in page.getLinks():
	    print(l)
    {'kind': 1, 'xref': 864, 'id': 2044810423488, 'from': fitz.Rect(249.71400451660156, 142.31201171875,
    295.9419860839844, 154.06298828125), 'type': 'goto', 'page': 1, 'to': fitz.Point(100.0, 200.0), 'zoom': 0.0}
    {'kind': 2, 'xref': 1090, 'id': 2044810422088, 'from': fitz.Rect(255.62600708007812, 257.48101806640625,
    301.85400390625, 269.23101806640625), 'type': 'uri',
    'uri': 'https://github.com/JorjMcKie/PyMuPDF-optional-material'}
    {'kind': 2, 'xref': 978, 'id': 2044810423768, 'from': fitz.Rect(183.56199645996094, 325.22698974609375,
    206.7729949951172, 336.97698974609375), 'type': 'uri', 
    'uri': 'https://pypi.python.org/pypi?:action=display&name=PyMuPDF&version=1.10.0'}
    >>>
    >>> #-------------------------------------------------------------------------------------------------
    >>> # now recreate the deleted link to open another file
    >>> #-------------------------------------------------------------------------------------------------
    >>> l = lnks[3]
    >>> l["kind"] = fitz.LINK_LAUNCH
    >>> l["file"] = "some.file"
    >>> page.insertLink(l)
    >>> for l in page.getLinks():
	    print(l)
    {'kind': 1, 'xref': 864, 'id': 2044810423768, 'from': fitz.Rect(249.71400451660156, 142.31201171875,
    295.9419860839844, 154.06298828125), 'type': 'goto', 'page': 1, 'to': fitz.Point(100.0, 200.0), 'zoom': 0.0}
    {'kind': 2, 'xref': 1090, 'id': 2044810422032, 'from': fitz.Rect(255.62600708007812, 257.48101806640625,
    301.85400390625, 269.23101806640625), 'type': 'uri',
    'uri': 'https://github.com/JorjMcKie/PyMuPDF-optional-material'}
    {'kind': 2, 'xref': 978, 'id': 2044810423488, 'from': fitz.Rect(183.56199645996094, 325.22698974609375,
    206.7729949951172, 336.97698974609375), 'type': 'uri',
    'uri': 'https://pypi.python.org/pypi?:action=display&name=PyMuPDF&version=1.10.0'}
    {'kind': 3, 'xref': 1251, 'id': 2044810423544, 'from': fitz.Rect(383.5790100097656, 526.2109985351562,
    430.5820007324219, 537.9609985351562), 'type': 'launch', 'file': 'some.file'}
