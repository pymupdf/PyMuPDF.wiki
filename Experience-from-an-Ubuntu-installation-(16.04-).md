When installing PyMuPDF with MuPDF 1.10/1.11 on Ubuntu, it is possible that some issues might pop up. Here is a list of the steps (tested on `Ubuntu 16.04/16.10` with `python 3.6`, but should work with other versions. Caveat: Tested with libraries only, no viewer used!) to resolve them.
* Get the MuPDF source from the site `wget https://mupdf.com/downloads/mupdf-1.11-source.tar.gz` (latest version as of writing. Others available here: https://mupdf.com/downloads/archive/)
* Once unpacked modify the `Makerules` file by adding `-fPIC` to the `CFLAGS` so: `CFLAGS += -Wall -fPIC` (this is near the top of the file so no need to search)
* Run the initial make: `make HAVE_X11=no HAVE_GLFW=no prefix=/usr/local`
* If no issues occur install: `make HAVE_X11=no HAVE_GLFW=no prefix=/usr/local install`
* Get the corresponding version of `PyMuPDF`: `git clone -b <correct branch> https://github.com/rk700/PyMuPDF.git`
* Edit the `setup.py` to point to the correct directories as indicated by the prefix used when making

`...
                       include_dirs=[  # we need the path of the MuPDF and zlib$
                                     #'/usr/include/mupdf',
                                     '/usr/local/include/mupdf',
                                     '/usr/local/thirdparty/zlib',
                                    ],
                       library_dirs=['/usr/local/lib'],
                       libraries=[
                           'mupdf',
                           #'crypto', #openssl is required by mupdf on archlinux
                           #'jbig2dec', 'openjp2', 'jpeg', 'freetype',
                           'mupdfthird',
                           ], # the libraries to link with
`
(Comment unnecessary libraries out)
* Run `python setup.py build`
If no exception is thrown install either with `python setup.py install` or `pip install .`
