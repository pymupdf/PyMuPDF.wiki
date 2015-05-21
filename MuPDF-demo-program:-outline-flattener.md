I have added an overhauled version of a PDF outline creator in the demo folder.  
It shows the use of some of the non-rendering capabilities of MuPDF.  
Some practical value may as well originate, because MuPDF only offers two options:  

1. an **outline printout** to file (simple tabbed lines or XML format)  
2. the first OutlineItem (**get_first()**) - from which you have to navigate through the rest of the item tree (with **get_next()** and **get_down()**).  

This little demo uses option 2 and creates a list of outline entries in the following format:  

**[[indent, title, pg_idx], [...], ...]**  

Where:  

**indent** = entry indent level, integer, starting from 1  
**title**  = entry title (utf-8)  
**pg_idx** = page number -1 (i.e. first page = 0)

The advantage is that you get a readily usable Python list (do not have to re-read the file output).  
By the way: if an outline item references a different document (PDF-internally represented by a GoToR action), MuPDF will record it in the right hierarchy location but sets the page number to zero.

MuPDF also in this respect compares favorably to other PDF tools:  
**Poppler:** I have not seen any way to access the outline at all (correct me if I am being blind).  
**PyPDF2:** Does provide a nested list of outline items. Each entry in this list is either an "atomic" outline item, or a sublist (containing child entries, and so on). Each atomic outline item contains (among others) the title and a reference to the **page object (!)**, **not** the page number. So you have to (1) recursively linearize the outline container  and (2) find a way to associate a page object reference with its page number (which is what you really want). If an outline item refers to another PDF file, PyPDF2 will completely ignore it.

![Example: SWIG Documentation PDF](c:\users\harald\desktop\SWIG_ol.jpg)











