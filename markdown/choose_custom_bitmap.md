### Ribbon Bitmap {#t158729 .heading3}

Specify a custom bitmap for your command.

A command is presented on the ribbon via a bitmap. Default bitmaps may
be used, but it is recommended to use custom bitmaps for each command.
Specify whether to use custom bitmaps and identify the bitmaps.

## Dialog Box Options {#dialog-box-options .heading2}

**Add Bitmap**

Select either **Do not add bitmap** (the default, uses default) or A**dd
custom bitmap**. If not adding a bitmap, then a default bitmap is used
if the command is added to the ribbon.

When you select **Add custom bitmap**, you can add a Large and Small
color bitmap selected from your drive.

**Large Color Bitmap**

Browse for the path and filename of the large color bitmap to be added
to the toolbar. The bitmap must be 32x32 pixels ARGB type.

**Small Color Bitmap**

Browse for the path and filename of the small color bitmap to be added
to the toolbar. The bitmap must be 16x16 pixels ARGB type.

Application commands must deliver bitmap files for their .NET commands.
There are two files expected for each command: large color and small
color. The BitmapRootFileName specified in the .xml file is the root
name for these two files, to which a specific suffix is attached. For
example, sample command 1 might use \"s1\" as the root of its bitmap
file names. The files on disk would be named s1_lc.bmp and s1_sc.bmp.
The framework takes the BitmapRootFileName provided and appends the
appropriate suffix and extension to obtain the filenames.

If the BitmapRootFileName is provided, but the files are not, then the
default GeoMedia bitmaps are used.
