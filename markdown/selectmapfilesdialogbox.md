### Select Map Files Dialog {#t121439 .heading3}

Use the resizable **Select Map Files** dialog to select the folders and
maps for feature classes.

### Dialog Options {#dialog-options .heading3}

**Available folders -** Lists all the available folders you have
selected. Initially it is empty. If the list is not empty upon opening,
the first folder in this list is pre-selected. The existing folders are
associated with the folder icon. The missing folders are associated with
a different folder icon and are shown in red color.

**New** - Opens the **Browse For Folder** dialog to browse and select
the folder or folders that contain your map files. You can select any
folder in which the required maps exist. The new folder is automatically
made the active folder.

**Change -** Change the selected folder to a new folder. Enabled when a
folder is selected in the **Available folders** list. 

If the selected folder also contains any selected coordinate system
files, then upon changing the folder, a message asks if the change
should reflect the selected coordinate system files.

When you click **No**, then a new folder is added to the folders list
and all the selected map files of the previous folder are attached to
the new folder irrespective of their existence and the coordinate system
files are not disturbed.

When you click **Yes**, then the previous folder is changed to the
selected folder and both selected map and coordinate system files are
attached to the changed folder irrespective of their existence. The
changed folder is automatically made the active folder.

**Remove -** Remove the selected folder from the **Available folders**
list. Enabled when a folder is selected in the **Available folders**
list.

**Map files -** Lists all of the map files in the selected folder. This
list is pre-populated with all selected map files of all the folders and
all the available map files in the selected folder. If all the folders
are selected, it lists all the map files of all the folders. Select a
map file by clicking the associated checkbox. Any non-existing map files
are displayed in red.

**Files of type** - Change the filter that controls which map files are
displayed in the **Map files** list. You can use wild card filter
strings separated by semicolons, such as par\*.dgn; inter\*.dgn. This
does not affect the selected map files. The filter is persisted in the
*.csd* file and is used for the selected folders. For any new folder,
the default filter is used. The default filter is \*.dgn for a
MicroStation V7 or MicroStation V8 template, and \*.dwg;\*.dxf for the
AutoCAD template.

**Select All** - Selects all the unselected files. Enabled when map
files are available in the **Map files** list and at least one map file
is not selected. Once all the map files are selected, the button is
disabled.

**Unselect All -** Unselects all the selected files. Enabled when map
files are available in the **Map files** list and at least one map file
is selected. When you click this button, all the selected files are
unselected and the button is disabled.

**OK -** Saves your changes and closes the dialog. If you have selected
coordinate system files, the first coordinate system file is associated
with each newly selected map that does not have an associated coordinate
system and all the newly selected map file will be associated with all
the feature classes that are not associated with map files.

**Cancel -** Closes the dialog without saving your changes.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

- When you remove a folder and there are *.csf* files in the folder that
  are associated with feature classes or map files, then a message
  informs you that the action will de-select those *.csf* files and the
  respective association will be lost.
- When you select map files, then the newly selected map files are
  associated with the first available *.csf* file.
- The same map files also get associated with all the feature classes
  that are not associated with any map files.
- The already selected map files (available when you enter the command)
  do not get associated with either *.csf* files or feature classes.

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
