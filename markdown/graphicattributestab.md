#### Graphic Attributes Tab {#t121446 .heading4}

The **Graphic Attributes** tab allows you to select the graphic
attributes for a feature class. Any enabled graphic attributes will be
available for use in GeoMedia.

### Tab Options {#tab-options .heading3}

**Graphic Attribute Name**

Lists the available graphic attributes that you can select for the
feature class.  This tab has a grid that is populated with the list of
all the graphic attributes (defined in the template file). To add a
particular graphic attribute to the schema of the feature class, you
must  to check the corresponding check box to the left of the **Graphic
Attribute Name**. The **Graphic Attribute Name** column of the grid is
read only. You must select all the graphic attributes you want the CAD
data server to expose for the new feature class. See the [AutoCAD
Scanner](autocadscanner.htm "AutoCAD Scanner"){#h121447 .jumptemplate
target="_self"}, [IGDS Scanner](igdsscanner.htm "IGDS Scanner"){#h121449
.jumptemplate target="_self"}, and [MicroStation Version 8
Scanner](microstationversion8scanner.htm "MicroStation Version 8 Scanner"){#h121451
.jumptemplate target="_self"} sections in the *Appendix* for the list of
the supported graphic attributes for each of the CAD data server
scanners.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} For IGDS/MicroStation V8 -based
projects, if the data has database linkages and if the CAD data server
has to serve up attribute data from the database, both the Database to
to Table Linkage (that is, **EntityNumber**) and the Database to Row
Linkage attribute (that is, **OccurenceNumber**) will be selected by
default. Either of the linkage attributes
(**EntityNumber**/**OccurenceNumber**) must be selected for every
database-linked feature class.

**Type**

Lists the data type defined for each graphic attribute. The **Type**
column of the grid is read only

**Select All**

Selects all of the graphic attributes for the feature class.

**Unselect All**

Unselects all of the graphic attributes.

**OK**

Saves all of your changes and closes the dialog box. If any map files
have been selected on the **Select Maps** dialog box and if no map file
has previously been associated with the feature class, then by default
all the selected map files will be associated with the feature class. If
any coordinate system files have been selected on the **Select
Coordinate System Files** dialog box and if no coordinate system file
has previously been associated with the feature class, then by default
the first coordinate system file will be associated with the feature
class.

**Cancel**

Closes the dialog box without saving your changes.

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [New (Feature Class Definition)                                       |
| Dialog](newfeatureclassdefinitiondialogbox.htm){target="_self"}       |
|                                                                       |
| [General Tab](generaltab.htm){target="_self"}                         |
|                                                                       |
| [Criteria Tab](criteriatab.htm){target="_self"}                       |
|                                                                       |
| [Tags Tab](tagstab.htm){target="_self"}                               |
|                                                                       |
| [Linkages Tab](linkagestab.htm){target="_self"}                       |
+-----------------------------------------------------------------------+
