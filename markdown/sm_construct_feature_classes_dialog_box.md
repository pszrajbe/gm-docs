###### Construct Feature Classes Dialog Box {#t341740 .heading6}

This dialog box displays when you click **Construct Feature Classes** on
the **Schema Manager** dialog box.

Use this dialog box to select the target connection in which the
selected schema\'s feature classes are to be created. It provides
options to select the coordinate system for each feature classes\'
graphic attribute.

### Dialog Box Options {#dialog-box-options .heading3}

**Target connection**

A list of the open read-write connections.  You can select any one of
the connections into which you want to create the selected schema.  The
first available connection is selected by default.

**Feature classes to output**

This grid allows you to select which feature class definitions to output
and also to modify a coordinate system for a given feature classes\'
graphic attribute.  It contains all the feature classes in the selected
schema and its geometry fields. By default it sets the default
coordinate system of the target connection to all the feature classes.
You can select more than one row of the grid by holding the SHIFT or
CTRL keys to set them all to a default coordinate system at a time. This
grid is enabled only when you select a target connection.

**Active**

**Lets you specify whether to create the feature class definition into
the target connection or not.  By default, all feature class definitions
are selected.**

**Feature Class**

The name of the feature class.

**Geometry Field**

The geometry fields available for the feature class.

**Coordinate System**

The coordinate systems defined in the target connection.  You can select
any one of them for a feature class.  You can also define a new
coordinate system.

**Select All**

Lets you select all the entries in the **Feature classes to output**
grid.

**Unselect All**

Lets you unselect all the entries in the **Feature classes to output**
grid.

**Set to Default**

Lets you set the coordinate system of all the selected feature classes
to the default coordinate system.  This button is only enabled you have
selected a row in the grid.

**Reset Default**

Displays the **[Default Coordinate
System](sm_default_coordinate_system_dialog_box.htm "Default Coordinate System Dialog Box"){#h342282
.jumptemplate target="_self"}** dialog box and lets you reset the active
default coordinate system to a different one.  This does not change the
definition of any feature class coordinate system. This button is
enabled when you select a valid target connection.

**OK**

Creates all the feature classes and its related metadata of the selected
schema into the target connection and dismisses the dialog box.  If you
defined a new coordinate system and associated a graphic attribute to
it, the coordinate system is stored in the target connection.  If a
feature class definition already exists in the target connection then
the **[Duplicate Feature
Class](sm_duplicate_feature_class_dialog_box.htm "Duplicate Feature Class Dialog Box"){#h342247
.jumptemplate target="_self"}** dialog is displayed asking you either to
rename, to replace the existing, or to skip the feature class
definition. A progress bar is displayed at the bottom of GeoMedia
Professional to indicate the progress of each feature class being
created. All the Picklists are populated into a single table named
**GSMPickListTable** with three columns -- value, description and
PickListName columns.

**Cancel**

Dismisses the dialog box without creating any feature classes or its
related metadata into the target connection.
