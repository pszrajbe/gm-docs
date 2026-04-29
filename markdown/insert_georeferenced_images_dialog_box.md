## Insert Georeferenced Images Dialog Box {#t131527 .heading2}

Use the **Insert Georeferenced Images** dialog box to insert one or more
geo-registered images into a warehouse.

### Dialog Box Options {#dialog-box-options .heading3}

**Georeference mode**

Specifies the georeferencing mode for image placement.  Select one of
the following modes:  Automatic (the default), GeoTIFF tags (if GeoTIFF
tags are available in the header), Intergraph GeoTie information,
Intergraph header matrix, USGS DOQ, World file, Other with internal
coordinate system, or Other with external coordinate system.  This
option is always defaulted to Automatic each time the command is
executed, so if you want a different mode, you must select it each time
you run the command.

**Coordinate system file**

Specifies a coordinate system information file, necessary when placing
an image using the following Georeferenced methods:  World file, By
Intergraph header matrix, or Other with external coordinate system.  A
coordinate system file contains the context needed to correctly
interpret the information stored in an image when it is placed.  It can
be either a MicroStation design file (.dgn) to which the image was
registered, or a binary file that defines the coordinate system to which
the image has been registered (.csf).  This binary file can be created
using the **Define Coordinate System File** executable that is delivered
with the software.

**Browse**

Accesses the **Browse for Coordinate System Information File** dialog
box.

**Selected images**

**Folder**

Specifies the name of the folder containing the appropriate image
file(s).

**Browse**

Accesses the **[Browse for
Folder](browse_for_folder_dialog_box.htm "Browse for Folder Dialog Box"){#h130918
.jumptemplate target="_self"}** dialog box, from which you can select an
existing folder.

**Extensions**

Specifies the file extension, which determines which files in the
specified folder will be listed for selection in the **Images** field
(the default extension is \*.\*).

**Available files**

Displays a list of all files in the specified folder that match the
specified extension.  To select a single file, highlight the file and
click the **\>** button pointing toward the **Selected files** field.
 To select all files, click the **\>\>** button.  To remove a file or
multiple files from the **Selected files** field, highlight the image(s)
and click the appropriate **\<** or **\<\<** button to remove them.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} If you select the **Automatic**
georeference mode, all the files selected from the **Available files**
list must match in coordinate system and method of georeferencing.  For
example, if the first selected file is a GeoTIFF file, then all
subsequent files must be GeoTIFF files that match the first one in their
coordinate system in order to be selected.  If the first selected file
has an associated world file, then all subsequent files must have
associated world files in order to be selected.  This selection is
handled automatically by the command.

**Selected files**

Displays the files selected from the **Available files** field.

**Insert images into**

**Warehouse**

Specify the read-write warehouse where you want to store the path to the
image.

**Image Feature class with matching coordinate system**

Specify the feature class with matching coordinate system to which the
image will be added.  You may specify an existing feature class, or type
a new feature class name into the field.  (Only existing feature classes
that share the same coordinate system as the selected images will be
displayed in this drop down list.)

**Image display**

**Add new legend entry for feature class**

Select this check box to add a new entry to the legend and to display
the images in the active map window.  This check box is always enabled
to display either new or existing feature classes.

**Style**

This button is accessible when you check **Add new legend entry for
feature class**. When you click on the **Style** button the **[Select
Style](select_style_dialog_box.htm "Select Style Dialog Box"){#h130970
.jumptemplate target="_self"}** [dialog
box](select_style_dialog_box.htm "Select Style Dialog Box"){#h130970_2
.jumptemplate target="_self"} is displayed. This allows you to specify
the image style to be applied to the new legend entry.

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} A valid image feature class must
have a primary key of type *autonumber*.  The **Insert Interactive
Image** and **Insert Georeferenced Image** commands will automatically
insert this key into any new image feature classes they create.  Image
feature classes created with other tools will not be usable unless they
also have a primary key of type **autonumber**.
