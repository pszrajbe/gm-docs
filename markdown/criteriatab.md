#### Criteria Tab {#t121454 .heading4}

The **Criteria** tab allows you to specify the **Attribute Name** and
**Classification Criteria** that allow the CAD data server to identify
and serve up a feature class.

### Tab Options {#tab-options .heading3}

**Attribute Name**

Lists the attributes available for the feature class. This tab has a
grid that is populated with all those graphic attributes that can be
used to set the criteria for the feature class. The **Attribute Name**
column of the grid is read only.

**Type**

Lists the data type defined for each attribute. The **Type** column of
the grid is read only.

**Classification Criteria**

Allows you to specify the criteria for a particular attribute that the
CAD data server is to use to identify the feature class. You must set
the criteria on a particular attribute by selecting the attribute (using
the check box in the first column) and specifying the values in the
**Classification Criteria** column. These values define the criteria the
CAD data server uses to decide if a graphic element is a member of the
feature class. See the appendix for the list of supported feature class
definition attributes. The criteria must be set on at least one
attribute for the feature class definition to be complete.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} **EntityNumber** must be included
in the feature classification criteria for MicroStation database-linked
feature classes.  Therefore, it will be automatically selected and
cannot be de-selected if the **This feature has database linkages**
option is selected.

You can key in individual values or a range of values. For attributes of
the Boolean type, you must enter either 1 for true or 0 for false. For
example, if all road features reside on level 1, you could key in 1 in
the **Classification Criteria** field. If road features were on levels 1
through 5, you could key in:

1-5

1,2,3,4,5

OR

1,2,3-5

**OK**

Saves all the changes you have made and closes the dialog box. If any
map files have been selected on the **Select Maps** dialog box and if no
map file has been previously associated with the feature class, then by
default all the selected map files will be associated with the feature
class. If any coordinate system files have been selected on the **Select
Coordinate System Files** dialog box and if no coordinate system file
has been previously associated with the feature class, then by default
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
| [Graphic Attributes Tab](graphicattributestab.htm){target="_self"}    |
|                                                                       |
| [Tags Tab](tagstab.htm){target="_self"}                               |
|                                                                       |
| [Linkages Tab](linkagestab.htm){target="_self"}                       |
+-----------------------------------------------------------------------+
