#### Error Handling {#t121472 .heading4}

In any particular command, all the mandatory information has to be
filled in before clicking **OK**. If any such information is missing or
is invalid, you are prompted with an error message to enter a valid
value. In the case of the defining a feature class, all the information
on all the tabs is validated when you click **OK**.

While creating or opening a *.csd* file, the input *.csd* file is
validated and appropriate error messages will be given. For example:

- If the template file is corrupt, then the following error message is
  displayed:
- *The selected template file is either invalid or corrupt.*
- If the *.csd* file is corrupt, then the following error message is
  displayed:
- *The selected CAD Schema definition file is either invalid or
  corrupt.*
- If the *.csd* file contains folders that do not exist, then the
  following error message is displayed:
- *One or more folders cannot be found. Use \"Select Maps\" or Select
  Coordinate System Files\" to change the folders.*
- If the *.csd* file contains map files that do not exist, then the
  following error message is displayed:
- *One or more map files cannot be found. Use the \"Select Maps\"
  command to edit.*
- If the *.csd* file contains coordinate system files that do not exist,
  then the following error message is displayed:
- *One or more coordinate system files cannot be found. Use the \"Select
  Coordinate System\" command to edit.*

In the **Select Maps** or the **Select Coordinate System Files** command
the following messages are displayed:

- If the selected folder does not exist, then the following error
  message is displayed:
- *This folder cannot be found. Do you want to change the folder?*
- While changing the folders in **Select Maps**, if there is any
  coordinate system file in the folder that is present in the *.csd*
  file, then the following message is displayed:
- *This folder is also used for coordinate system files. Do you want
  this same change to the coordinate system files folder?*
- While changing the folders in the **Select Coordinate System Files**
  command, the above message is changed accordingly.
- If selected map files are unselected or folders containing selected
  map files are removed, then when you click on **OK,** the decision
  message displayed is:
- *Some of the unselected or removed map files are associated with
  feature classes or with coordinate system files.*\
  *Click* **Yes** *to disassociate the map files.*
- While in **Select Coordinate System Files**, the above message is
  changed accordingly, as follows:
- *Some of the unselected or removed coordinate system files are
  associated with feature classes or map files*\
  *Click Yes to disassociate the coordinate system files.*
- If you change the folder of coordinate system files and the already
  selected map files are also contained in the new folder then the
  following message is displayed:
- *This folder is also used for map files. Do you want to make this same
  change to the map files folder?*
- When you try to remove an existing folder in the **Select Coordinate
  System Files** dialog box, the following message is displayed:
- *Removing this folder will also remove the coordinate system files in
  the folder.*\
  *Do you want to continue?*
- When you try to remove an existing folder in the **Select Map Files**
  dialog box, the following message is displayed:
- *Removing this folder will also remove the map files in the folder.*\
  *Do you want to continue?*

In feature class definition dialog boxes, the following messages are
displayed:

- For invalid feature class name the displayed message is:
- *Feature class name is not set to a valid value. The name must start
  with a letter and can only contain letters, numbers, and/or
  underscores.*
- Without selecting the primary geometry, if you change the tab from
  **General** to any other tab, then the following error message is
  displayed:
- *A geometry type must be specified for the feature class.*
- If you click **OK** on the dialog box without specifying the criteria,
  then the following error message is displayed:
- *Classification criteria must be specified for the feature class.*
- If you give an invalid value as the criteria for any attribute on the
  criteria tab, then the following error message is displayed:
- *Invalid values: Attribute "%s"*
- If you enter an invalid table or field name in the **Linkage** tab,
  then the following error message is displayed:
- *Invalid/missing database table name or linkage field name.*\
  *Do you want to continue?*
- If tag information is incomplete on the **Tags** tab, then the
  following error message is displayed:
- *Incomplete tags information.*
- If any of the selected tags has the same name as that of the primary
  key field for graphic only features (for example, ID), then the
  following error message is displayed:
- *The primary key for the graphic only features has the same name as
  one of the selected tags.*\
  *The tag field name must be unique.*
- If any of the selected tags has the same name as that of the primary
  key field for database-linked features, then the following error
  message is displayed:
- *The primary key for the database linked features has the same name as
  one of the selected tags.*\
  *The tag field name must be unique.*
- If any of the selected tags has the same name as that of the selected
  graphic attributes, the following error message is displayed:
- *One of the graphic attributes has the same name as one of the
  selected tags.*\
  *The tag field name must be unique.*
- If you try to delete the selected feature classes, then the following
  error message is displayed:
- *Are you sure you want to delete the selected feature classes?*
- If you try to unselect both EntityNumber and OccurrenceNumber
  attributes for a database linked feature class, then the following
  error message is displayed.
- *Either EntityNumber or OccurrenceNumbe attribute must be selected for
  feature classes with database linkages.*\
  *Are you sure you want to unselect both of these attributes?*

In the **Connection** command from the **Options** menu, the following
messages are displayed:

- If the *.ini* file you entered does not exist, then the following
  error message is displayed:
- *The INI file does not exist.*

In the **Primary Unique Key** command, the following messages are
displayed:

- If you try to unselect the primary unique key for the graphic only
  feature classes, then the following error message is displayed:
- *A graphic only feature class must have a primary unique key.*
- If you try to unselect the primary unique key for the database linked
  feature classes in case of a *.csd* file built from the MicroStation
  template file, then the following error message is displayed:
- *A database linked feature class must have a primary unique key.*

In the **Advance Database Linkage** command, the following messages are
displayed:

- If you try to unselect the graphic to database table linkage, then the
  following error message is displayed:
- *A database linked feature class must have the database table linkage
  information.*
- If you try to unselect the graphic to database row linkage, then the
  following error message is displayed:
- *A database linked feature class must have the row linkage
  information.*

In the **Update Map MBRs** command, the following messages are displayed
only for a *.csd* file built upon unknown templates:

- If you try to enter invalid MBR values, then the following error
  message is displayed:
- *Enter a valid coordinate value.*
- If all the MBR values are not entered, then the following error
  message is displayed:
- *All the four extents of the selected map are required.*

While saving the *.csd* file, all the information entered will be
validated and an appropriate error message will be given. For example:

- If no feature class is defined for the *.csd* file, the following
  error message is displayed:
- *At least a single feature class must be defined to save the csd
  file.*
- If the feature class is not associated with any map, the following
  message is displayed:
- *The feature class %s is not associated with any map. Each feature
  class should be associated with at least one map.*
- If the feature class is not associated with any coordinate system
  file, while the associated map files are associated with coordinate
  system files, the following message is displayed:
- *The feature class %s is not associated with any coordinate system.
  Each feature class should be associated with one coordinate system.*
- If the map is not associated with any coordinate system file, the
  following message is displayed:
- *The map %s is not associated with any coordinate system. Each map
  should be associated with one coordinate system.*
- If the *.csd* file contains some folders for maps or *.csf* files,
  which do not exist, then the following error messages is displayed:
- *One or more folders cannot be found. Use \"Select Maps\" or Select
  Coordinate System Files\" to change the folders.*\
  *Do you want to save the file without changing the folders?*
- If the path of the coordinate system files selected earlier is
  changed, the following error message is displayed:
- *One or more coordinate system files cannot be found. Use the \"Select
  Coordinate System Files\" command to edit.*
- If the *.csd* file contains coordinate system files that do not exist,
  then the following error message is displayed:
- *One or more coordinate system files cannot be found. Use the \"Select
  Coordinate System Files\" command to edit or save without editing.*\
  *Do you want to save the file without editing?*
- If the *.csd* file contains map files that do not exist, then the
  following error message is displayed:
- *One or more map files cannot be found. Use the \"Select Map\" command
  to edit or save without editing.*\
  *Do you want to save the file without editing?*
- If the *.csd* file contains coordinate system files that do not exist,
  then the following error message is displayed:
- *One or more coordinate system files cannot be found. Use the \"Select
  Coordinate System Files\" command to edit or save without editing.*\
  *Do you want to save the file without editing?*

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [Appendix](121470.htm){target="_self"}                                |
|                                                                       |
| [CAD Server Schema](cadserverschema.htm){target="_self"}              |
|                                                                       |
| [AutoCAD Scanner](autocadscanner.htm){target="_self"}                 |
|                                                                       |
| [IGDS Scanner](igdsscanner.htm){target="_self"}                       |
|                                                                       |
| [MicroStation Version 8                                               |
| Scanner](microstationversion8scanner.htm){target="_self"}             |
|                                                                       |
| [Rich Text Format (RTF) Specification](rtfspec.htm){target="_self"}   |
+-----------------------------------------------------------------------+
