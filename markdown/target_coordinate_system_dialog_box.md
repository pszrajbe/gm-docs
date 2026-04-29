## Target Coordinate System Dialog Box {#t131502 .heading2}

Select **Target Coordinate System** on the
**[Advanced](advanced_tab_(output_to_feature_classes).htm "Advanced Tab (Output to Feature Classes)"){#h131499
.jumptemplate target="_self"}** tab of the **Output to Feature Classes**
dialog box to open this dialog box.  With this dialog box you can
perform the following:

- Review a coordinate system of a source feature class as well as the
  target warehouse coordinate systems.
- Set a coordinate system for one or more new target feature classes at
  a time.
- Review target warehouse coordinate systems.
- Assign a new coordinate system to one or more new target feature
  classes at a time.  
- Set the source coordinate systems to the target feature classes for
  multiple selected rows at a time that are being output in **New**
  output mode.

### Dialog Box Options {#dialog-box-options .heading3}

**Coordinate systems**

Displays a list of the available coordinate system names in the target
warehouse as well as a special entry entitled **Maintain Source
Coordinate Systems**.  Select a coordinate system for which you want to
review or assign to one or more selected target feature classes that are
being output in the **New** mode.  If only one row has been selected in
the grid on the **Advanced** tab of the main dialog, then the default
selection in this control is the target feature class coordinate system
as seen on the grid.  If multiple rows have been selected in the grid
and all of them have got their coordinate system from the source
warehouse, then the **Maintain Source Coordinate Systems** entry will be
selected in this control.

If the name of a coordinate system is blank, the command will be
provided with a temporary name following the convention in Database
utilities (for example,  \<Unnamed 1\>, \<Unnamed 2\>,  \<Unnamed 3\>).

If same name has been given to multiple coordinate systems, the command
will append a numeric suffix to actual name. For example, if two
coordinate systems have same name *WGS84*, then the temporary names for
those coordinate systems will be *WGS84(1)* and *WGS84(2)*.

**Description**

Displays the description of the selected coordinate system.  This field
is read-only.

**New**

Select to access the **[Coordinate
System](geoworkspace_coordinate_system_d.htm "GeoWorkspace Coordinate System Dialog Box"){#h130808
.jumptemplate target="_self"}** **Properties** dialog box and to define
a new coordinate system for one or more target feature classes.

**Review**

Select to access the **Coordinate System Properties** dialog box to
review the selected coordinate system.

**Assign**

Click to assign the selected coordinate system to the selected target
feature class(es) being output in the **New** mode.  If the **Maintain
Source Coordinate Systems** item is selected for assignment to a
multi-geometry-field feature class, the coordinate system of the primary
geometry field of the source will be assigned to all the geometry fields
in the target feature class.
