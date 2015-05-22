This demonstrates the superior rendering capabilities of MuPDF.  
I did try the same thing with Poppler two weeks ago - and got lost in all sorts of problems around RGBA vs. A-RGB. Could not figure out a solution.  
In addition, there seems to be no way to access a document's outline with Poppler. Another annoyment is, that I, as a WIndows user, have to install that big PGI (200 MB!) module just to get to an installation of Poppler altogether.  

So, happily, after MuPDF now works on my Windows, I can get back to what I was doing before ...  
To access the program, have a look at PDF_display.py in the demo folder of the repository.

**Tkinter**  

This example can easily be adopted to Tkinter. You need the imports  

    from Tkinter import Tk, Canvas, Frame, BOTH, NW
    from PIL import Image, ImageTk  

and do the following to display each PDF page image:  

    #-----------------------------------------------------------------
    # MuPDF code
    #-----------------------------------------------------------------
    page = doc.load_page(page - 1)             # load the page
    rect = page.bound_page()                   # rectangle representing it
    width = int(rect.get_width())              # width in pixels
    height = int(rect.get_height())            # height in pixels
    pix = ctx.new_pixmap(fitz.fz_device_rgb,   # create an empty RGB pixmap
                         width, height)
    pix.clear_pixmap(255)                      # clear it with color "white"
    dev = pix.new_draw_device()                # create a "draw" device
    page.run_page(dev, fitz.fz_identity, None) # render the page
    data = pix.get_samples()                   # point to pixel area

    #-----------------------------------------------------------------
    # Tkinter code
    #-----------------------------------------------------------------
    self.img = Image.frombytes("RGBA", [width, height], data)
    self.photo = ImageTk.PhotoImage(self.img)
    canvas = Canvas(self, width=self.img.size[0]+20, 
                    height=self.img.size[1]+20)
    canvas.create_image(10, 10, anchor=NW, image=self.photo)
    canvas.pack(fill=BOTH, expand=1)

It seams that wxPython does occasionally have problems displaying an image based on **wx.BitmapFromBufferRGBA(..., data)**. Doing the same thing with Tkinter for the same PDF works ok.
Don't know why.
It works, if you write the page out to a .png temp file **(pix.write_png())** and then display this PNG with wxPython.  
**Anyone any idea what is happening?**  
For now, I have added some corrective code to use ``wx.BitmapFromBuffer`` instead of ``wx.BitmapFromBufferRGBA``. This seems to be working fine - just the transparency is being ignored.