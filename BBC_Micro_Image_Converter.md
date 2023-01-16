# BBC Micro Image Converter

***formally known as Image2BBC***

### Introduction

This tool performs the conversion of BBC micro screen modes to BMP, etc.
and vice versa, converting modern images into a BBC micro-compatible
format. It will also include teletext converter functionality in the
future.

This program is still a work in progress so you should use entirely at
your own risk. As always I would appreciate any comments, suggestions
for improvement or bug reports that anyone may have.

[Discuss BBC Micro Image
Converter](http://www.retrosoftware.co.uk/forum/viewforum.php?f=27)

Image2BBC Electron User Group Review of early Alpha release:
<http://www.acornelectron.co.uk/eug/revs/dreamland/r-imag.html>

### Downloads

***BBC Micro Image Converter for Windows 0.20***
Latest version. See change log below.
<http://www.dfstudios.co.uk/temp/img2bbc/Image2BBC.zip>

***Image2BBC for Linux 0.12 Mon Mar 19, 2007 11:44 pm***
Quick and nasty port. Note though that this does not work and the GUI
isn't correct.
<http://www.dfstudios.co.uk/temp/img2bbc/Image2BBC.tar.gz>

***Slideshow disc images*** Based on images that have been converted
using an early Alpha release of Image2BBC converter.
Sat Feb 10, 2007 9:11 pm:
<http://www.dfstudios.co.uk/temp/img2bbc/gallery.zip>
Fri Jan 05, 2007 9:30 am:
<http://www.dfstudios.co.uk/temp/img2bbc/converted_images.zip>

Just load either of the disc images into your favourite emulator and
press Shift-Break to run it.

### Change Log

*BBC Micro Image Converter 0.20 Fri Jun 15, 2007 1:42 pm*
- Activated import BBC screen function (although unfinished)
- Renamed to BBC Micro Image Converter to reflect the BBC-\>image
conversion functionality (and future Mode 7 'teletext' conversion
functionality)
- Reorganised the menus a bit
- Added Solarise function

The import BBC screen function is still very buggy, primarily due to the
limitations of the current GUI (the new one isn't ready yet!). To import
an image you will need to set the screen mode to what you want first,
then the image will be imported at that screen mode. From there you can
treat the image more-or-less as normal.

*Image2BBC 0.14 Thu May 31, 2007 3:36 pm*
- Added a QVGA (320 x 240) resolution option
- Added two more dithering options
- Reclassified Image2BBC as a beta release since it has been publicly
available for some time now

*Image2BBC 0.13 Update 2 Thu Mar 22, 2007 12:41 am*
- minor bug fix (error in PPM loader)

*Image2BBC 0.13 Update 1 Wed Mar 21, 2007 3:29 pm*
- Added support for Amiga image formats (\*.iff, \*.ilbm and \*.lbm)
- Added support for Windows cursor images (\*.cur)
- Added support for PPM files (currently untested)
- Minor bug fix in the new image loaders

*Image2BBC 0.13 Wed Mar 21, 2007 12:50 am*
- Added support for GIF, WMF, EMF and ICO image formats (EMF currently
untested as I don't have any images in this format)
- Extended the image file format filter to include the extensions .rle,
.upi, .jfif and .jpe
- Added the Shiau-Fan dither method
- Added a modified version of the Shiau-Fan dither method
- Added some additional error checking
- Fixed some bugs

*Image2BBC 0.12 Fri Mar 16, 2007 4:08 pm*
- Started rewriting parts of the code to allow for easier porting to
other platforms.
- Completely rewritten dithering routines. Rather than having numerous
individual routines for each dither method, they are now stored as a
simple matrix which is then processed by a generic dithering algorithm.
Consequently the executable size has now been reduced. It is now also a
lot easier to implement new dithering methods. This has also fixed a bug
which I had missed in one of the dithering algorithms.
- Added the false version of the 'Floyd-Steinberg' dithering
algorithm.
- Modularised code resulting in a further reduction in executable
size.
- Some improvements made to the histogram function.
- Some general improvements and enhancements.
- Bug fixed a possible division by zero error in the Auto-process Level
routine.

*Image2BBC 0.11 Sun Mar 04, 2007 11:22 pm*
- Added brightness, contrast and gamma controls. In the 'Brightness and
Contrast' window I have not got around to putting in the individual RGB
channels yet. The only option at present is the adjustment of all the
channels simultaneously.
- Added histogram function
- Some changes made to the user interface (e.g. changing of 'Retain
Aspect Ratio' to 'Stretch Image')
- A few 'under the bonnet' refinements made

*Image2BBC 0.10 Sun Feb 25, 2007 8:30 pm*
- Auto-process image, helps to lighten and darken images and can improve
the colour as well.
- Image flip/rotate functions
- Invert image
- Greyscale image (slighty improves the resulting conversion to
monochrome screens in some cases)
- Some optimisations to some of the dither routines
- Removed second auto-palette function in preparation of a newer
improved routine
- Lots of sections of the code rewritten
- Loads of bug fixes

*Image2BBC 0.91 Fri Feb 23, 2007 9:02 pm*
- new conversion engine, image handling routines have been completely
rewritten so that they are a lot faster than previous versions. The
conversions are now completed in lightning quick time! New engine uses
direct memory access to the images which is many times faster rather
than working on them using standard image routines. For even the most
complex conversion it is almost instantaneous rather than upto just over
6.5 seconds on my system for the previous routines.

*Image2BBC 0.9 Thu Feb 22, 2007 10:24 pm*
- Basic tool bar (should keep garfield happy! ;) ), although more tools
will be added shortly
- Full screen preview of converted image
- Option to use NTSC screen resolutions (i.e. vertical resolution of 200
pixels instead of 256)
- Facility to save converted images as BMPs, JPEGs or PNGs in addition
to BBC screen dumps
- Some more optimisations and general improvements in stability

*Image2BBC 0.87? Wed Feb 21, 2007 1:37 pm*
- BUGFIX: Certain images cannot be loaded
- also removed some redundant code.

*Image2BBC 0.86? Wed Feb 21, 2007 12:24 pm*
- Attempted BUGFIX: Certain images cannot be loaded

*Image2BBC 0.85? Wed Feb 21, 2007 11:46 am*
- Attempted BUGFIX: Certain images cannot be loaded

*Image2BBC 0.84? Wed Feb 21, 2007 10:47 am*
- Partial BUGFIX: Certain images cannot be loaded
- changed the zoomed preview so that you click on the image to close the
window

*Image2BBC 0.83? Tue Feb 20, 2007 6:42 pm*
now includes drag'n'drop as per garfield's suggestion
Just drag the icon of a supported image file into the window and it
should load automatically.

*Image2BBC 0.82? Tue Feb 20, 2007 1:25 pm*
- Added the screen resolution to the converted image preview (thanks
garfield! ;) )
- Made some optimisations so that the converter is now 4-5 times
faster!
- Some other minor changes

*Image2BBC 0.81? Sat Feb 17, 2007 6:54 pm*
fixes a minor bug.

*Image2BBC 0.8 Thu Feb 15, 2007 10:45 pm*
new features include:

\- New dithering algorithms
- Optional dithering by serpentine method
- Zoomed preview
- Optional aspect ratio correction

There have also been a LOT of other "under the bonnet" improvements and
optimisations plus a number of bug fixes.

*Image2BBC Release 0.7? Sat Feb 10, 2007 4:48 pm*
The only change in this version is that it now creates .inf files when
an image is saved for use by programs such as BBC Explorer.

*Image2BBC Release 0.6? Fri Feb 09, 2007 3:02 pm*
New features are:
- You can now select your own palette.
- You have a choice of two auto-palette routines.
- Added an option to enable/disable the smoothing of scaled images.
Before this was on by default, but some images (e.g. screenshots of PC
games with CGA graphics) look better with this off.

*Image2BBC Release 0.5? Sun Jan 14, 2007 3:21 am*
Things that it doesn't do at present include user selectable palettes
and saving of info files for easy transfer to BBC disk images via
something like BBC Explorer. You can either create the info file
yourself (or just copy the one created by Jon's program and edit it as
appropriate), edit the file information in your file transfer software
or just use something like '\*LOAD <filename> 3000' when loading it to
load it to the correct memory location.

There are a number of things such as another method of the auto-palette
routine that are not currently accessible via the current GUI. There are
also a number of other dither routines that I have still to add plus a
few other routines. There are also some optimisations still needing to
be done too.

There is only one file in the archive. No other dependencies are
necessary.