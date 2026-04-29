#### General Tab {#t121444 .heading4}

The **General** tab allows you to specify the **Name**, **Geometry
type**, and **Primary geometry** for a feature class.  You can
optionally specify whether you want to serve/expose database attributes
by enabling the database linkage option. For AutoCAD *.csd* files, you
can also specify whether the feature class has tags.

For AutoCAD *.csd* files, there is an additional **This feature class
has tags** checkbox on the **General** tab and two additional tabs
(**Tags** and **Linkages**). These two tabs are enabled only if the
respective checkboxes are selected. In case of an \"unknown\" type of
scanner the feature class will have neither the database linkage nor the
block attributes.

For .*csd* files of type "MicroStation V8", there is an additional
checkbox **This feature class has tags** on the **General** tab and an
additional tab (**Tags**). This tab is enabled only if the **This
feature class has tags** checkbox is selected.

### Tab Options {#tab-options .heading3}

**Name**

Allows you to specify the name of the new feature class. You can edit
the feature class name. You must key in a valid, unique name for the
feature class in the **Name** field.

**Geometry type**

Allows you to specify the geometry type for the new feature class by
selecting the check box by one or more geometry types. This is a list of
all the geometry fields. Select the **Geometry type**(s) for the feature
class by checking  the respective check box(es) to the left of each
**Geometry type**. You can select multiple geometry types for a feature
class. In this case, the feature class will have multiple geometry
columns. Graphic elements that do not conform to the geometry type
chosen are served up with NULL values in the geometry column. For
example, if **Line** is chosen as the geometry type and if the feature
class is defined as all graphics (that is, all the graphics of the
**Compound** geometry type) on level 1, then **Point**, **Text**, and
**Area** geometries that are found on level 1 will be served up with
NULL as the value in the geometry column.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} Point geometry will contain the
origin point for text and text node elements. If you want to use a text
feature for spatial operations, both **Point** and **Text** attributes
should be exposed, and **Point** should be selected as the primary
geometry.

**Primary geometry**

Allows you to specify the geometry type that is the primary geometry
type for the new feature class, by selecting it from the drop-down list
of geometry types. The choices available on the list are:

- **PointGeometry**
- **LinearGeometry**
- **AreaGeometry**
- **TextGeometry**

This is a mandatory field. **TextGeometry** can be set as the primary
geometry type only when no other geometry type is selected.

**This feature class has database linkages**

Allows you to specify that the new feature class has database linkages.
This option (along with the **Tags** tab and the **Linkages** tab) will
appear only for AutoCAD, MicroStation V7, and for the MicroStation V8
template *.csd* files. This check box must to be checked if the feature
class has block attribute information (which is also known as **Tags**).
Upon checking this check box, the **Linkages** tab is enabled. If a
feature class is linked to a database table, all the attributes from
that table will be exposed in GeoMedia. The **Linkages** tab allows you
to specify the database table name and the link field name associated
with the feature class. If the primary key for database linked feature
classes has not been specified, then by default the link field name will
be taken as the primary unique key.

**This feature class has tags (block attributes)**

Allows you to specify that the new feature class has tags. This option
only appears if your *.csd* file is of the AutoCAD type. Select this
option if the feature class has block attribute information (also known
as tags). When you select this option, the **Tags** tab will be enabled.

**This feature class has tags**

Allows you to specify that the new feature class has tags. This option
only appears if your .*csd* file is of the MicroStation V8 type. Check
this option if the feature class has non-graphical information (also
known as tags). When you select this option, the **Tags** tab will be
enabled.

**OK**

Accepts your input and closes the dialog box.

**Cancel**

Dismisses the dialog box without saving the parameters you entered.

``` preformatted-small
```

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [New (Feature Class Definition)                                       |
| Dialog](newfeatureclassdefinitiondialogbox.htm){target="_self"}       |
|                                                                       |
| [Graphic Attributes Tab](graphicattributestab.htm){target="_self"}    |
|                                                                       |
| [Criteria Tab](criteriatab.htm){target="_self"}                       |
|                                                                       |
| [Tags Tab](tagstab.htm){target="_self"}                               |
|                                                                       |
| [Linkages Tab](linkagestab.htm){target="_self"}                       |
+-----------------------------------------------------------------------+
