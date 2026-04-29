#### Creating Coordinate-System Files from Design Files {#t285396 .heading4}

You can easily create a coordinate-system file (*.csf*) from an
IGDS/MicroStation design file (.*dgn*) with **Define Coordinate System
File**. This utility can read a .*dgn* file if you:

1.  Drag the .*dgn* file from **Explorer** onto the **Define Coordinate
    System File** icon.

    OR

2.  Rename the file from a .*dgn* extension to a .*csf* extension and
    then double click to open the file in **Define Coordinate System
    File**.

    OR

3.  After invoking the **Define Coordinate System File** utility from
    the **Start** menu, select the **Load** button. Then on the **Load
    Coordinate System From File** dialog box, change the **Files of
    type** selection to **Design** **Files (\*.dgn)**.

Note that **Define Coordinate System File** can *only* read .*dgn*
files, *not* write to them. The software reads MicroStation Version 8
and older *.dgn* file formats. The only format this utility can write to
is the .*csf* (OLE compound files structured-storage) format.

**Define Coordinate System File** reads .*dgn* files with or without a
type-56 element. Without a type-56 element, it reads only the
information on working units (storage units) and global origin (storage
center) from the type-9 element. It then sets the projection to
Rectangular Grid, which means no algorithm is defined to get from
Projection to Geographic coordinates. With a valid type-56 element, in
addition to reading the type-9 element, this utility reads projection
and datum information from the type-56 element.

A potential workflow to use this capability would be when you have
.*dgn* data, and 1) the .*dgn* data does not contain a type-56 element
with projection information, and 2) the information of the .*dgn* about
working units (storage units) and global origin (storage center) is
valid.

In this case, if you know the projection information, you may want to
use **Define Coordinate System File** to read the working units and
global origin information of the .*dgn*. You would then use the utility
to define the projection and datum, and you would save the information
out to a .*csf* file.

+--------------------------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                                             |
|                                                                                      |
| [Working with Coordinate Systems](285428.htm){target="_self"}                        |
|                                                                                      |
| [Geodetic Information](GeodeticInformation-CSS.htm){target="_self"}                  |
|                                                                                      |
| [Storage Units](286298.htm){target="_self"}                                          |
|                                                                                      |
| [Default Values](286299.htm){target="_self"}                                         |
|                                                                                      |
| [Defining or Editing a Coordinate System                                             |
| File](defining_or_editing_a_coordinate_system_file.htm){target="_self"}              |
|                                                                                      |
| [Configuring for Datum                                                               |
| Transformations](ConfiguringforDatumTransformations(GMP,GM,GMV).htm){target="_self"} |
+--------------------------------------------------------------------------------------+
