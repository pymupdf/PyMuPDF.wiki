This demonstrates the superior rendering capabilities of MuPDF using wxPython as the display manager.  
To access the program, have a look at PDF_display.py in the demo folder of the repository.

**Tkinter**  

This demo can easily be adopted to Tkinter. You need the imports  

    from Tkinter import Tk, Canvas, Frame, BOTH, NW
    from PIL import Image, ImageTk  

and do the following to display each PDF page image:  

    #-----------------------------------------------------------------
    # MuPDF code
    #-----------------------------------------------------------------
    page = doc.loadPage(page - 1)              # load the page
    rect = page.bound().round()                # representing rectangle
    # create RGBA Pixmap for the rectangle
    pix = fitz.Pixmap(fitz.Colorspace(fitz.CS_RGB), rect)
    pix.clearWith(255)                         # start with "white"/"intransparent"
    dev = fitz.Device(pix)                     # create a Pixmap device
    page.run(dev, fitz.Identity)               # render the page

    #-----------------------------------------------------------------
    # Tkinter code
    #-----------------------------------------------------------------
    self.img = Image.frombytes("RGBA",
                               [rect.width, rect.height],
                               str(pix.samples))
    self.photo = ImageTk.PhotoImage(self.img)
    canvas = Canvas(self, width=self.img.size[0]+20, 
                    height=self.img.size[1]+20)
    canvas.create_image(10, 10, anchor=NW, image=self.photo)
    canvas.pack(fill=BOTH, expand=1)

**wxPython Issue**  
It seams that wxPython does occasionally have problems displaying an image based on the function ``wx.BitmapFromBufferRGBA(..., data)``. Doing the same thing with Tkinter for the same PDF works ok.
Don't know why.  
It works, if you write the page out to a .png temp file (with MuPDF function ``pix.writePNG(file)``) and then display this PNG with ``wx.Bitmap(file, wx.BITMAP_TYPE_PNG)``.  
It also works with the ``wx.BitmapFromBuffer(..., data)`` function.   

**Anyone any idea what is happening?**  
For now, I have added some corrective code to use ``wx.BitmapFromBuffer`` instead of ``wx.BitmapFromBufferRGBA``. This seems to be working fine - just the transparency is being ignored.