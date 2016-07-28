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
    pix = doc.getPagePixmap(pno - 1)      # create pixmap for a page

    #-----------------------------------------------------------------
    # Tkinter code
    #-----------------------------------------------------------------
    self.img = Image.frombytes("RGBA",
                               [pix.width, pix.height],
                               str(pix.samples))
    self.photo = ImageTk.PhotoImage(self.img)
    canvas = Canvas(self, width=self.img.size[0]+20, 
                    height=self.img.size[1]+20)
    canvas.create_image(10, 10, anchor=NW, image=self.photo)
    canvas.pack(fill=BOTH, expand=1)
