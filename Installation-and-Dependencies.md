## Setting up a Windows Python Environment

You need at a minimum NumPy, SciPy, and Matplotlib to run the core PyHSPF modules. If you want to use the included preprocessing and calibration tools, you will need Pillow, PyShp, and GDAL also. On 64-bit Windows Python at the time of writing, NumPy and SciPy have not released official 64-bit builds. There are unofficial builds that have worked for me at http://www.lfd.uci.edu/~gohlke/pythonlibs/. It seems the 64-bit Python3 builds for Matplotlib now require dateutil, pytz, pyparsing, and six (hopefully these will not all be needed in the future).

The following is a transcript from a successful build for 64-bit Python 3.3 on Windows:

Installed Python 3.3 64 bit for Windows (from Python.org; requires some hunting).

From http://www.lfd.uci.edu/~gohlke/pythonlibs/#gdal installed:
- numpy
- scipy
- Pillow
- matplotlib
- gdal
- pyshp
- dateutil
- pyparsing
- pytz
- six

Installed PyHSPF - successful run of example1.py

