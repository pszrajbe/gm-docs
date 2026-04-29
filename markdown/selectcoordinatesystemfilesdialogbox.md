### Select Coordinate System Files Dialog {#t121440 .heading3}

Use the resizable **Select Coordinate System Files** dialog to specify
the coordinate system files to be associated with the feature classes
and with the map files. While working with IGDS design files, you can
use either a *.dgn* file that contains a type-56 element as the
coordinate system file, or you can use a *.csf* file. When working with
AutoCAD drawing files or MicroStation V8 design files, you must use a
*.csf* file. This command works in the same way as **Feature Class \>
Select Maps** command.

### Dialog Options {#dialog-options .heading3}

**Available folders -** Lists all the available folders you have
selected. Initially it is empty. If the list is not empty when the
dialog is initially opened, the first folder in this list is
pre-selected.

**New -** Opens the **Browse For Folder** dialog to browse for and
select the folder or folders that contain your map files. You can select
any folder in which the required maps exist. The new folder is
automatically made the active folder.

**Change -** Change the selected folder to a new folder. All the
selected files of selected folder are attached to the folder
irrespective of their existence in the new folder location. The changed
folder is automatically made the active folder. Enabled when a folder is
selected in the **Available folders** list. 

**Remove -** Remove the selected folder from the **Available folders**
list. Enabled when a folder is selected in the **Available folders**
list.

**Coordinate system files -** Lists all of the coordinate system files
in the selected folder. This list is pre-populated with all available
selected coordinate system files. If all the folders are selected, it
lists all the coordinate system files of all the folders. Select a
coordinate system file by clicking the associated checkbox.

**Files of type** - Change the filter that controls which map files are
displayed in the **Coordinate system files** list. You can use wild card
filter strings separated by semicolons, such as *par\*.csf*;
*inter\*.csf*. This does not affect the selected coordinate system
files. The filter is persisted in the *.csd* file.

**Select All -** Selects all the unselected files. Enabled when map
files are available in the **Coordinate system files** list and at least
one map file is not selected. Once all the coordinate system files are
selected, the button is disabled.

**Unselect All -** Unselects all the selected files. Enabled when map
files are available in the **Coordinate system files** list and at least
one coordinate system file is selected. When you click this button, all
the selected files are unselected and the button is disabled.

**OK -** Saves your changes and closes the dialog. By default, the first
selected coordinate system file is associated with all the selected map
files and with all the feature classes that do not have an association
with coordinate system file.

**Cancel -** Closes the dialog without saving your changes.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

- When you remove a folder in this command and there are map files in
  this folder that are associated with feature classes, then a message
  informs you that the action will de-select those map files and the
  association of feature class to map file will be lost.
- When you select *.csf* files, then the first available newly selected
  *.csf* file gets associated with all the map files and feature classes
  that are not associated with any *.csf* files.
- The same *.csf* files also get associated with all the feature classes
  that are not associated with any *.csf* files.
- The already selected *.csf* files (available when you enter the
  command) do not get associated with either map files or feature
  classes.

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
| [Update Map MBRs Dialog](updatemapmbrsdialogbox.htm){target="_self"}  |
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
