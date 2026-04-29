### Publish to GeoMedia SmartStore Warehouse Dialog Box {#t121742 .heading3}

The following sections describe the menus, fields, list boxes, and
buttons on the ****Publish to GeoMedia SmartStore Warehouse**** dialog
box:

### Dialog Box Options {#dialog-box-options .heading3}

****File Menu****

****Publish Now****

If all of the SmartStore Profile parameters on the dialog box have been
defined, selecting ****Publish Now**** will publish the selected feature
classes to the designated SmartStore warehouse.

****New Profile****

Resets all fields, buttons, and so forth, on the dialog box and allows
you to create a new SmartStore Profile. If the previous Profile was not
saved, a message box is displayed that asks if you want to save the
Profile before the dialog box is reset.

****Open Profile****

Opens a common dialog box that allows you to select an existing
SmartStore Profile for editing or publishing. If the previous Profile
was not saved, a message box is displayed that asks if you want to save
the Profile before loading the Profile file.

****Save Profile****

Saves an existing SmartStore Profile. If edits were made, the original
Profile file is overwritten.

****Save Profile As****

Opens a common dialog box that allows you to save the SmartStore Profile
file.

****Exit****

Exits the program.

****Tools Menu****

****Preselect All Attributes****

If selected, all attributes in the ****Attributes**** list box are
checked by default.

****Preselect Geometry Fields****

If selected, the first geometry field in the ****Geometries**** list box
is checked by default.

****Input Warehouse****

****Connection Name****

Displays the name of the current connection. The ****Connection Name****
text box is for display only; keyins and edits are not allowed. The
****Connection Name**** is set in the ****Warehouse Connection
Wizard****.

****New Connection****

Starts the Warehouse Connection Wizard to allow you to make a warehouse
connection. The connection name is written in the ****Connection
Name**** text box, and various parameters, such as the database name and
location, are stored internally and saved as parameters in the
SmartStore Profile.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} Passwords are stored in the
SmartStore Profile. If the database used in a connection has a password,
it will be stored in the Profile, and you should use the appropriate
security for the file.

****Feature Classes****

Presents a list of feature classes that can be published to the
SmartStore warehouse. Each feature class is preceded by a check box.
Selecting the feature class will either check or un-check the box. When
a feature class is selected (checked), the column names are displayed in
the ****Attributes**** and ****Geometries**** list boxes. The available
feature classes in the list are obtained either from the
****GFeaturesTable**** (if it exists) or from ****TableDefs****. In the
latter case, all GeoMedia metadata tables are filtered out. When editing
an existing SmartStore Profile, the feature classes previously selected
will be displayed in the list box as checked. Only the checked feature
classes will be published.

****Attributes****

Presents a list of column names associated with the selected feature
class. Fields containing geometries are displayed in the
****Geometries**** list box. Each attribute name is preceded by a check
box. Selecting an attribute name will either check or un-check the box.
For a new SmartStore Profile, all of the boxes are checked by default.
You can change this default behavior by selecting ****Tools \> Preselect
All Attributes**** to turn off that option. When editing an existing
Profile, the previously selected attribute names will be checked. Only
the checked attributes will be published.

****Geometries****

Presents a list of the geometry column names associated with a feature
class. In most instances, there is only a single geometry column
associated with a feature. However, if multiple geometry columns are
present, only one may be selected for publishing to the SmartStore
warehouse. A SmartStore warehouse can only accommodate one geometry
field per feature. For features that have more than one geometry column,
you can publish data that includes one geometry field to one SmartStore
warehouse, the second geometry field to a second SmartStore warehouse,
and so on. Then, when you run the product, you can make connections to
multiple SmartStore warehouses in order to access all geometries. Only
the checked geometry column will be published.

****Select All****

Selects all the ****Feature classes**** or ****Attributes****.

****Clear All****

De-selects all the ****Feature classes**** or ****Attributes****.

****Output SmartStore Warehouse****

****Name****

Allows you to key in the path and name of a SmartStore warehouse, or if
you used the ****Browse**** button, it displays the path and name of the
SmartStore warehouse. If you choose an existing SmartStore warehouse,
the contents of the SmartStore warehouse are overwritten when publishing
occurs. The SmartStore warehouse name is a required parameter.

****Browse****

Opens a common dialog box that allows you to select an existing
SmartStore warehouse or to define the path and name for a new warehouse.
The SmartStore warehouse path and name are displayed in the ****Name****
text box.

****Coordinate System****

****Use default coordinate system of input warehouse****

Selecting this option specifies that you do not want SmartStore to
transform the data to a new coordinate system and that you want
SmartStore to use the coordinate system from the input warehouse.

****Transform data to new coordinate system****

Selecting this option specifies that you want SmartStore to transform
the data from the input warehouse to a new coordinate system by using a
coordinate system (*.csf*) file that you specify in the ****New
Coordinate System File (.csf)**** field.

****New Coordinate System File (.csf)****

If you selected ****Transform data to new coordinate system****, this
field allows you to key in the path and name of a coordinate system
(*.csf*) file to use to transform data from the input warehouse. If you
use the ****Browse**** button to find a coordinate system file, this
field displays the path and name of the coordinate system file you
select. If you selected ****Transform data to new coordinate system****,
the coordinate system filename is required.

****Browse****

Opens a common dialog box that allows you to select an existing
coordinate system file. The coordinate system file path and name are
displayed in the ****Coordinate System File Name**** text box.

****Publish 3D coordinates check box****

If checked, the exact geometry values for the Z-coordinates will be
published in the SmartStore warehouse file of version 3.02 which is
compatible with G/Technology 10.0.2 or 10.1. It no more publishes DDC
files of version 3.01. If the box is unchecked (default), the
Z-coordinate values will not be published, and the SmartStore warehouse
file version will be 2.01.

### Workflows {#workflows .heading3}

The following are general workflows for creating and editing a
SmartStore Profile (*.ssp*).

Creating a new SmartStore Profile

1.  Select **GeoMedia Desktop 2023 \> Publish to GeoMedia SmartStore
    Warehouse** from **Start** menu.
2.  Select the ****New Profile**** menu item under the ****File****
    pull-down menu.
3.  Select the ****New Connection**** button to display the Connection
    Wizard.
4.  Complete the Connection Wizard to create a connection.
5.  By default, all feature classes in the input connection are
    selected. If desired, use the ****Clear All**** and ****Select
    All**** buttons to select or de-select feature classes.
6.  Select the feature classes to be published by selecting the check
    boxes in the ****Feature classes**** list. As each feature class is
    selected, a list of the feature class' attributes and geometries is
    displayed.
7.  Select the attributes to be published by selecting the check boxes
    in the ****Attributes**** list.
8.  Select the geometry to be published by selecting a check box in the
    ****Geometries**** list box. Only one geometry field for a feature
    class can be published. Additional geometries must be published to
    separate map files.
9.  Browse or key-in the path and name of a new GeoMedia SmartStore
    warehouse.
10. If you want to transform the data to a different coordinate system,
    browse for or key in the path and name of an existing coordinate
    system file (*.csf*). The SmartStore warehouse requires that a
    *.cdf* file be associated with the warehouse. If no coordinate
    transformation is associated with the input warehouse, the publish
    operation will produce errors.
11. If you want to preserve Z-coordinate values in the SmartStore
    warehouse file, select the ****Publish 3D coordinates**** check box.
    The output SmartStore file version will be 3.02 with this option
    selected. Otherwise, the output SmartStore warehouse file version
    will be 2.01.
12. Select ****Save Profile As**** from the file pull-down menu, and
    using the ****Save As**** dialog box, save the parameters for the
    Profile.
13. To publish interactively, select the ****Publish Now**** menu item
    from the ****File**** pull-down menu.
14. Select ****Exit**** from the ****File**** pull-down menu to exit the
    process.
15. To run in batch mode,  use *SmartPub.exe* with the saved Profile as
    input on the command line. If you require logging, the path and name
    of a log file can also be given in the command line.

Workflow for editing an existing SmartStore Profile

1.  Select ****GeoMedia Desktop 2023 \> Publish to GeoMedia SmartStore
    Warehouse**** from **Start** menu.

2.  Select the ****Open Profile**** menu item under the ****File****
    pull-down menu.

3.  Use the ****Browse**** button, or key in the path and name of an
    existing SmartStore Profile.

4.  Select the feature classes to add or remove from the Profile by
    checking or unchecking the appropriate boxes in the ****Feature
    classes**** list.

5.  For selected feature classes, add or remove attributes from the
    Profile by checking or un- checking the appropriate boxes in the
    ****Attributes**** list.  Add or remove geometry from the Profile by
    checking or un-checking the appropriate box in the
    ****Geometries**** list box.  Only one geometry field can be
    selected if there are multiple geometries in the feature class.

6.  Accept the default name and path for the output SmartStore
    warehouse, or provide a new name to publish to.

7.  Accept the default coordinate system file, or, if transforming to a
    different coordinate system, browse for or key in the path and name
    of an existing coordinate system file.

8.  Select ****Save Profile**** from the ****File**** pull-down menu to
    save the Profile.

    ![light_bulb_icon](light_bulb_icon.png){#f769381_1
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} This will overwrite
    the existing parameters.  To save as a new Profile, use ****Save
    Profile As****.

9.  Publish the data immediately, or exit the process and use the
    Profile at a later time, either interactively or in a batch process.

+---------------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                                  |
|                                                                           |
| [Overview of the Publish to GeoMedia SmartStore Warehouse                 |
| Utility](121739.htm){target="_self"}                                      |
|                                                                           |
| [Publishing the SmartStore                                                |
| Warehouse](smartprofpublishing_the_smartstore_wareho.htm){target="_self"} |
|                                                                           |
| [Publish to GeoMedia SmartStore                                           |
| Warehouse](publish_to_geomedia_smartstore_warehouse.htm){target="_self"}  |
|                                                                           |
| [SmartStore Profile                                                       |
| Format](smartstore_profile_format.htm){target="_self"}                    |
|                                                                           |
| [Log File Format](log_file_format.htm){target="_self"}                    |
|                                                                           |
| [About Hexagon](573725_12.htm){target="_self"}                            |
|                                                                           |
| [Product Documentation Copyright and Terms of                             |
| Use](759985_11.htm){target="_self"}                                       |
+---------------------------------------------------------------------------+
