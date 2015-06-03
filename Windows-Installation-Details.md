This describes how to install python-fitz in a Windows 7 system with Python 2. Most of this should also apply to Windows versions beyond 7.  
python-fitz is also known to work with Python 3. I will provide any consequential changes of this once I have tested it.  

This version works with newest version of MuPDF (version 1.7a as of writing this wiki).

# Step 1: Download python-fitz
Download this repository and unzip it. This will give you a folder, which I called ``PyFitz``.

# Step 2: Download MuPDF 1.7a
Download MuPDF version 1.7(a) source, and unzip it. I called the resulting folder ``mupdf17``, which I put inside ``PyFitz`` as a subdirectory.

# Step 3: Generate MuPDF
Now it becomes interesting:  
With Visual Studio under Windows, everything is fairly simple, once you have understood what you must do.  

## 3.1 Enter Visual Studio
Enter VS and open the solution located in dir in ``PyFitz\mupdf17\platform\win32``: ``mupdf.sln``.  
If your VS version is newer than the format found there, VS will now automatically upgrade all projects (.vcproj) to .vcxproj versions.  
  
## 3.2 Build the VS mupdf solution
Change the "active solution configuration" to Release Win32 (in ``BUILD.Configuration Manager ...``).  
**Important:**  If your Python depends on a different C/C++ compiler than the one of your Visual Studio version, you now have to adjust **each project** in the solution to reflect the correct compiler / linker and include directories.  
I used a VS property sheet to achieve this fairly elegantly, see ``examples/VCppPython27.props``.   
**Important:** Do not forget to temporarily switch off / disable your antivirus software before building. Several EXE files are being generated **and executed** during the build. If antivirus interfers here (and it should!!), the process will probably break.  

Now invoke ``BUILD solution``.  
This process will generate all sorts of stuff. Among it are the 3 little utilities ``mupdf.exe``, ``mutool.exe`` and ``mudraw.exe`` of the mupdf non-source download package.

# Step 4: Build / Setup python-fitz
The VS build process in the previous section also generates the following two objects: ``libmupdf.lib`` and ``libthirdparty.lib``. If you followed the directory layout of this description, they are located in ``PyFitz\mupdf17\platform\win32\Release``.  
In your ``setup.py``, either point to this directory via ``library_dirs = ['./mupdf17/platform/win32/Release']``, or copy them over to the directory of ``setup.py`` (``PyFitz``).  

# Conclusion
In a Windows VS configuration you can forget all about the hassle with these 3rd party products. The downloaded source package contains them in the correct directories and ``thirdparty.lib`` is automatically generated to contain them all-in-one.  
My configuration:  
Win 7 SP1, Python(x,y) 2.7.9, Visual Studio Community 2013, (different!) VC++ version for Python: "Visual C++ for Python" (free download from Microsoft).  

# Final Remark (unrelated): vcvarsall.bat
I am one of those who have problems with this "``unable to locate vcvarsall.bat``"-message during python setups.  
The following cmd file is a solution (based on a recommendation in [Python Bug Reports](http://bugs.python.org/issue23246)):

    PUSHD "C:\Program Files (x86)\Common Files\Microsoft\Visual C++ for Python"
    CALL vcvarsall.bat x86
    SET DISTUTILS_USE_SDK=1
    SET MSSdk=1
    POPD
    python %*

If you put the above lines in something called ``python++.cmd``, you can now build python-fitz as an extension using the following command, and you no longer should be getting troubles with ``vcvarsall.bat``:  

    python++ setup.py install