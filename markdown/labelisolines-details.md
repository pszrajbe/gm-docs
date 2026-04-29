#### Label Isolines {#t367330 .heading4}

On the **Grid** tab, in the **Utilities** panel, click **Grid \> Label
Isolines**.

This command labels previously existing, unlabeled isolines **(generated
with the [Isolines](isolinegeneration-details.htm "Isolines"){#h367560
.jumptemplate target="_self"} command).**

### Input {#input .heading3}

An isoline feature class generated with the Isolines command (on the
**Grid** tab, in the **Analysis** panel, click **Surface \> Isolines**.)
 The feature class must be a polyline feature class that has both an
**IsolineValue** and a **Major** attribute.

### Results {#results .heading3}

A feature class that contains the labels generated for the selected
isoline feature.  The feature class has a user-defined name.

### Details {#details .heading3}

**Source**

**Isoline feature**

The dropdown list enables the user to select an isoline feature class
for labeling.

**Details**

Selecting this check box will enable the controls in the Details group
box.

**Precision**

Indicates the precision (number of digits after the decimal) of the
isoline labels.  The default value is 1 which means integer with no
digits after the decimal.

**Orientation**

The orientation of the label with respect to the map window.  The
orientations available are:

Top of map

Bottom of map (default)

Left of map

Right of map

**Minimum isoline length**

Specify the minimum length an isoline must be for the isoline to be
labeled.  The units are the same as the **Distance units** specified on
the **Units and Formats** tab of the **GeoWorkspace Coordinate System**
dialog box in GeoMedia Desktop.

**Place one label at isoline mid point**

This option will place one label at the mid point of an isoline.  This
point is calculated as half the distance between the start and end point
of the isoline.

**User specified spacing**

This option calculates the number of labels using the value entered in
the **Spacing** field.

**Spacing**

Type the distance to put between labels.  The first label will be placed
this distance from the start point of the isoline.  All the labels will
be equally spaced at this distance.  The units are the same as the
**Distance units** specified on the **Units and Formats** tab of the
**GeoWorkspace Coordinate System** dialog box in GeoMedia Desktop.

**Font**

This button invokes the GeoMedia **Select Style dialog**, where you can
select style properties for the labels, such as font and text size.

**Display frame**

This check box reflects the **Display Frame** setting on the **Style
properties** dialog, but allows you to set it without bringing up the
**Style definition** dialog.  The value of this check box (checked or
unchecked) will stay synchronized with the value of the **Display
frame** check box on the **Style Properties** dialog. The default value
is checked.

**Result feature class**

Type the name of the output feature class that contains the labels
generated for the selected isoline feature.

**Place results in map window**

Select the check box to display the output labels in the active map
window.

[Label Isolines
Example](label_isolines_example.htm "Label Isolines Example"){#h368046
.jumptemplate target="_self"}
