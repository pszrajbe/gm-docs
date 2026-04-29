### Update Map MBRs Dialog {#t121469 .heading3}

Use the resizable **Update Map MBRs** dialog to get the minimum bounding
rectangle (MBR) information for the map files in your .csd file. Enabled
only when the map files have been selected.

### Dialog Options {#dialog-options .heading3}

**Select All -** Select all of the unselected map files for processing.

**Unselect All -** Unselect all of the selected map files.

**Apply -** Processes the selected map files for MBR values and updates
them to the .csd file. Enabled when you select one or more map files.

Clicking **Apply** updates the **X Low**, **X High**, **Y Low**, and **Y
High** fields and saves the values to the .csd file. If the map file
cannot be processed, the **X Low**, **X High**, **Y Low**, and **Y
High** are updated with NULL values. If a particular map file could not
be opened, then the **Status** column is updated with relevant
information. For \"Unknown\" .csd file type, clicking **Apply** updates
the keyed-in MBR values to the .csd file.

**Close -** Closes the dialog.

Grid Control

1st column - Select the map file.

2nd column - Selected map files irrespective of their association to a
feature class.

**X Low, X High, Y Low, Y High** MBR columns - Non-editable for .csd
files built from the known template files (AutoCAD, MicroStation V7, and
MicroStation V8). For \"unknown\" type .csd files, you must key in these
values. 

**Map File Status** column - Present only for known template files
(AutoCAD, MicroStation V7, and MicroStation V8).

Once you select at least one map, click **Apply.** The files are
populated with the MBR coordinates of the map files and saves those
coordinates to the .csd file. If a particular map file could not be
opened, then the **Map File Status** column is updated with the relevant
information. If the map file cannot be processed, the MBR values are
updated with NULL values.

For \"unknown\" type .csd files, the **X Low**, **X High**, **Y Low**,
and **Y High** columns are editable to key in MBR values. You can update
the MBR values by keying in the values by selecting a particular map
file.

Click **Apply** to update the keyed in MBR values to the .csd file. If a
particular map file could not be opened, then the **Map File Status**
column is updated with the relevant information. If the map file cannot
be processed, the MBR values are updated with NULL values.

Updating Map MBRs

Update the MBR coordinates of the selected map files of a .csd file in
one of the following ways:

- **Running the DefCSD utility \--** If you have a .csd file for which
  MBR coordinates of the selected map files are not updated, then you
  can run the preferred Update MBRs command from the **Options** menu
  after opening the .csd file.
- **Using command line \--** If you want to update only the MBR
  coordinates of an existing .csd file without opening the dialog, then
  use either of these two command line options.
  - **defcsd \<.csd file name with the path\> /u** - where the argument
    **/u** causes the software to update the MBR coordinates without
    opening the dialog. The software displays an error message if
    automatic MBRs calculation functionality is not supported for a
    particular type of scanner. In this case, you must explicitly open
    the Define CAD Server Schema File utility and key in the MBR
    coordinate values for each map using the **X Low**, **X High**, **Y
    Low**, and **Y High** fields.
  - **updatembr \<csd file name with the path\>** - This option is
    supported for backward compatibility. The functionality of this
    command line option is exactly the same as the earlier one. The
    UpdateMBR executable is a wrapper around the DefCSD functionality.
    The UpdateMBR utility internally calls the DefCSD utility with the
    parameter **/u**.

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [Overview of the Define CAD Server Schema File                        |
| Utility](121424.htm){target="_self"}                                  |
|                                                                       |
| [Define CAD Server Schema                                             |
| File](defcsdcadserversetuputility.htm){target="_self"}                |
|                                                                       |
| [Running Define CAD Server Schema                                     |
| File](defcsdrunningthecadserversetuputi.htm){target="_self"}          |
|                                                                       |
| [CAD Server Definition                                                |
| Workflow](defcsdcadserverdefinitionworkflow.htm){target="_self"}      |
|                                                                       |
| [Menus](menus.htm){target="_self"}                                    |
|                                                                       |
| [Define CAD Server Schema File                                        |
| Dialog](definecadserverschemafiledialogbox.htm){target="_self"}       |
|                                                                       |
| [Select Map Files                                                     |
| Dialog](selectmapfilesdialogbox.htm){target="_self"}                  |
|                                                                       |
| [Select Coordinate System Files                                       |
| Dialog](selectcoordinatesystemfilesdialogbox.htm){target="_self"}     |
|                                                                       |
| [Define Feature Class                                                 |
| Dialog](definefeatureclassdialogbox.htm){target="_self"}              |
|                                                                       |
| [New (Feature Class Definition)                                       |
| Dialog](newfeatureclassdefinitiondialogbox.htm){target="_self"}       |
|                                                                       |
| [Edit Coordinate System to Map Associations                           |
| Dialog](editcoordsystomapassdb.htm){target="_self"}                   |
|                                                                       |
| [Edit Coordinate System to Feature Class Associations                 |
| Dialog](editcoordsystofeaclassdb.htm){target="_self"}                 |
|                                                                       |
| [Edit Feature Class to Map Associations                               |
| Dialog](editfeacltomapassdbhtm.htm){target="_self"}                   |
|                                                                       |
| [Specify Connection Parameters                                        |
| Dialog](specifyconnectionparametersdialogbox.htm){target="_self"}     |
|                                                                       |
| [Primary Unique Key                                                   |
| Dialog](primaryuniquekeydialogbox.htm){target="_self"}                |
|                                                                       |
| [Advanced Database Linkage                                            |
| Dialog](advanceddatabaselinkagedialogbox.htm){target="_self"}         |
|                                                                       |
| [.INI File](inifile.htm){target="_self"}                              |
|                                                                       |
| [Appendix](121470.htm){target="_self"}                                |
|                                                                       |
| [About Hexagon](573725_3.htm){target="_self"}                         |
|                                                                       |
| [Product Documentation Copyright and Terms of                         |
| Use](759985_2.htm){target="_self"}                                    |
+-----------------------------------------------------------------------+
