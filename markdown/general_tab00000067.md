## General Tab (Feature Class Properties) {#t131553 .heading2}

Displays general information about the [feature
class](javascript:toggleInline('130930') "feature class"){#h130930
.expandinginlinetemplate target="_self"}[ The classification to which
each instance of a feature is assigned. For example, a data set
generally consists of several feature classes, such as roads, bridges,
schools, and churches.]{#d130930 .expandinginline style="display:none"}.
For GeoMedia Professional, GeoMedia Advantage, and GeoMedia Essentials,
you can manage the coordinate system for the primary geometry field of
the feature class. All fields and options are read-only in GeoMedia
Viewer.

### Tab Options {#tab-options .heading3}

**Name**

Displays the name of the feature class. This area is read-only if you
click **Review** on the **Feature Class Properties** dialog box;
otherwise, it is editable.

**Description**

Displays a description of the feature class. This area is
[read-only](javascript:toggleInline('131363') "read-only"){#h131363
.expandinginlinetemplate target="_self"}[ A warehouse connection that
allows you to view and analyze data\--not make changes to the
data.]{#d131363 .expandinginline style="display:none"} if you click
**Review** on the **Feature Class Properties** dialog box; otherwise, it
is editable.

![](17665.gif){#f17665 .alialloutputsgraphic height="14" width="35"
vspace="0" hspace="0" align="bottom" border="0"} The **Description**
field has a maximum length of 255 characters.  If you type more, only
the maximum number of characters is assigned to the Text property, and
the extra characters are truncated.  Furthermore, in double-byte
character set (DBCS) systems like Chinese, each character can take up to
two bytes instead of only one, which further limits the number of
characters you can type in this field.

**Geometry type**

Specifies the geometric type of the feature class. The geometric types
available are point, line, area, compound, text, image, and none. This
area is editable if you click **New** or **Copy** on the **Feature Class
Properties** dialog box; otherwise, it is read-only.

**Coordinate System**

Allows you to manage the coordinate system definition for the primary
geometry field of the feature class.  For a new feature class, this is
the inherent default coordinate system.  For an existing feature class
being edited or reviewed, this is the coordinate system assigned to the
primary geometry field.   All available coordinate systems in the
warehouse are listed alphabetically with an icon for each to indicated
its validity and default status (non-default, default, temporary, or
invalid).

**Save As Default**

Sets the selected coordinate system to be the default for the read-write
warehouse and assigns it to the feature class.  Only one coordinate
system can be set as the default.

**Properties**

Click to review or edit the selected coordinate system definition on the
**[Coordinate
System](geoworkspace_coordinate_system_d.htm "GeoWorkspace Coordinate System Dialog Box"){#h130808
.jumptemplate target="_self"}** dialog box.  (For existing coordinate
systems in the warehouse, the Coordinate System dialog box is displayed
as read-only.  For new coordinate systems, the dialog box is displayed
as read-write.)  You can then save all changes to a new coordinate
system definition, with the modified coordinate system captured and
assigned to the primary geometry field of the feature class, and the new
coordinate system added to the displayed list.  If the coordinate system
was identified as the default warehouse coordinate system, this
information is also written to the warehouse.

**New**

Click to define a new coordinate system on the **Coordinate System**
dialog box and assign it to the feature class.  When a coordinate system
in the warehouse is modified, the new coordinate system definition is
added to the list and is assigned the temporary coordinate system bitmap
as this coordinate system has not yet been written to the warehouse.
 Once added, the new coordinate system can be edited and/or set as the
default in the warehouse.

**Connect string**

Displays the connect string for an attached table.

**Source table**

Displays the name of the data source table.
