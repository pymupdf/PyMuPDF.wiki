    #!/usr/bin/env python
    # -*- coding: utf8 -*-

    import fitz, sys
    #==============================================================================
    # MuPDF Outline Flattener
    #==============================================================================
    '''
    This is a demo program for using some of the non-rendering capabilities of
    MuPDF.
    For a given PDF specified in sys.argv[1] this program will scan through the
    outline entries and create a linear list of them, i.e. the entry tree is
    flattened out.
    This is much the same you can achieve with the print_outline function, except
    you have it in a nice python list instead of a file.
    Format:
            [indent, title, page]
    Where:
    indent = indentation level starting with 1 (integer)
    title = title of the entry (utf-8)
    page = page index (page 1 = 0, integer)
    '''
    #==============================================================================
    # This class exists just for call pattern simplicity
    #==============================================================================
    class IV_linear():
        def __init__(self):
            self.lvl = 0                 # records the current indentation level
            # last outline entry with indent level = index in this list
            # (will there ever be more than 10 indentation levels?)
            self.ltab = [0]*10
            self.liste = []              # this will contain the outline entries

    #==============================================================================
    # Logic to create the outline list
    #==============================================================================
    def get_ol_list(outline, iv):
        entry = outline.get_first()
        while entry:
            while entry:                 # process one OutlineItem
                iv.lvl += 1              # this is its indent level
                # one outline line
                zeile = [iv.lvl, entry.get_title(), entry.get_page()]
                iv.liste.append(zeile)   # append it
                iv.ltab[iv.lvl] = entry  # record OutlineItem in the level table 
                entry = entry.get_down() # go to OutlineItem child
            
            # no more children, look for brothers and sisters 
            entry = iv.ltab[iv.lvl].get_next()
        
            if entry:                    # have any?
                iv.lvl -= 1              # prepare for processing: decrease lvl recorder 
                continue
            else:                        # no kids, no brothers, now what?
                while iv.lvl > 1 and not entry:
                    iv.lvl -= 1          # go look for brothers of the parents
                    entry = iv.ltab[iv.lvl].get_next()
                if iv.lvl < 1:           # no more relatives found: done
                    return
                iv.lvl -= 1
        return

    #==============================================================================
    # Main program
    #==============================================================================
    fn= sys.argv[1]

    # acquire context area
    ctx = fitz.Context(fitz.FZ_STORE_UNLIMITED)
    # open the document
    doc = ctx.open_document(fn)
    print "Number of pages:", doc.count_pages()
    # get the outline object
    outline = doc.load_outline()
    # prepare the numbers container
    iv = IV_linear()
    # get the linear outline list
    if outline:
        get_ol_list(outline, iv)
        for o in iv.liste:
            print "\t"*(o[0] - 1), o[1], ' -  page', o[2]