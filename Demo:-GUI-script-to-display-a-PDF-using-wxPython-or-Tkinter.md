# PDFdisplay.py
This demonstrates the superior rendering capabilities of MuPDF using wxPython as the display manager.  
To access the program, have a look at [PDFdisplay.py](https://github.com/rk700/PyMuPDF/blob/master/demo/PDFdisplay.py) in the demo folder of the repository.

# Changes in PyMuPDF v1.9.2
The program now supports the display of links contained in a page. When activating this option, the next displayed page will mark any link with a blue-lined frame. When clicking such a link, the respective action will be performed. Supported are links within the document (`GoTo`), links to other documents (`GoToR`, in this case `subprocess.Popen` is used to display the requested document with the standard PDF reader), links to web sites (`URI`) and named destinations.

# Adapt for Tkinter
This demo can easily be adopted to Tkinter. You need the imports  

    import fitz
    from Tkinter import Tk, Canvas, Frame, BOTH, NW
    from PIL import Image, ImageTk  

and do the following to display each PDF page image:  

    #-----------------------------------------------------------------
    # PyMuPDF code: doc = fitz.open(...), and pno integer 1-based page
    #-----------------------------------------------------------------
    pix = doc.getPagePixmap(pno - 1)      # create pixmap for a page
    # defaults are used: zoom = 100%, RGBA
    #-----------------------------------------------------------------
    # Tkinter code
    #-----------------------------------------------------------------
    self.img = Image.frombytes("RGBA", [pix.width, pix.height], pix.samples)
    selfphoto = ImageTk.PhotoImage(self.img)
    canvas = Canvas(self, width=self.img.size[0]+20, 
                    height=self.img.size[1]+20)
    canvas.create_image(10, 10, anchor=NW, image=self.photo)
    canvas.pack(fill=BOTH, expand=1)

# Using wxPython-Phoenix
When using this newest wxPython version, you can simply use its new ``pdfviewer`` class. This class uses PyMuPDF as its default PDF module (falling back to PyPDF2 if PyMuPDF is unavailable). Here is the sample code provided in the online [documentation](https://wxpython.org/Phoenix/docs/html/wx.lib.pdfviewer.html#module-wx.lib.pdfviewer).

