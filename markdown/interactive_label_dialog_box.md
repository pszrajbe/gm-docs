## Insert Interactive Label Dialog Box {#t131214 .heading2}

Select **Vector \> Annotation \> Text and Labels \> Insert Text and
Labels \>** **[Insert Interactive
Label](inserting_labels_interactively.htm "Inserting Labels Interactively in GeoMedia Professional"){#h131211
.jumptemplate target="_self"}** (GeoMedia Professional) to open the
**Insert** **Interactive Label** dialog box. This dialog box lets you
select the feature class containing features to be labeled and the
content, layout, and position of the label.

### Dialog Box Options {#dialog-box-options .heading3}

**Label features in**

Specify the feature class or query containing features to be labeled
from the list of all categories, reference features, queries, and
connections available in the GeoWorkspace.

**Output labels to**

Specify the feature class from connections, reference features, or
categories to which the labels will be output.

**Content**

Specify the content of the label.

**Attributes**

Specify one or more attributes from the list of available attributes for
the input feature class. When an attribute is selected, it is displayed
in the **Layout** text box at the current cursor position. (The cursor
should remain displayed in the **Layout** text box as you select
attributes.)

**Layout**

Displays the selected attributes. You may format the label by typing any
constant text intermixed with any attributes, by placing new lines, and
so forth. (Press CTRL+ENTER to create a new line in the text box.)

**Placement**

Specifies the orientation and alignment of the label.

**Alignment**

Specify one of the nine available alignments for the label.

**degrees (angle entry)**

Sets the angle for placement of interactive labels when the placement
orientation is **Place at angle**. The default angle is 0 degrees. This
option is only enabled when **Place at angle** is the selected
orientation mode. The angle unit and precision settings are based on the
current settings defined for the **Angle** type listed in the default
units and precision settings defined on the **Units and Formats ([Units
and Formats Tab in GeoMedia Professional and GeoMedia
Advantage](units_and_formats_tab_gmp.htm "Units and Formats Tab in GeoMedia Professional and GeoMedia Advantage"){#h130833
.jumptemplate target="_self"}, [Units and Formats Tab in GeoMedia
Essentials and GeoMedia
Viewer](units_and_formats_tab_gmv.htm "Units and Formats Tab in GeoMedia Essentials and GeoMedia Viewer"){#h130833
.jumptemplate target="_self"})** tab of the **GeoWorkspace Coordinate
System** dialog box.

**Orientation**

Select the mode for label placement. The following modes are available:

**Place at angle**

Places the label at the angle specified in the degrees field. This mode
is the default orientation mode, at 0 degrees. The valid range is -360
to 360 degrees. The angle unit and precision settings are based on the
current settings defined for the Angle type listed in the default units
and precision settings defined on the **Units and Formats ([Units and
Formats Tab in GeoMedia Professional and GeoMedia
Advantage](units_and_formats_tab_gmp.htm "Units and Formats Tab in GeoMedia Professional and GeoMedia Advantage"){#h130833_2
.jumptemplate target="_self"}, [Units and Formats Tab in GeoMedia
Essentials and GeoMedia
Viewer](units_and_formats_tab_gmv.htm "Units and Formats Tab in GeoMedia Essentials and GeoMedia Viewer"){#h130833_2
.jumptemplate target="_self"})** tab of the **GeoWorkspace Coordinate
System** dialog box.

**Rotate dynamically**

Places the label, allowing you to specify rotation angle dynamically for
each label instance. This mode labels by two clicks. The first click
places the label; the second click determines the label rotation.
Rotation is dynamically displayed until the second click. You can also
optionally modify the character spacing to expand or retract the text
string. If you need to control spacing, you can use the mouse wheel or
(+) and (--) keys after the second click to increase or decrease the
character spacing.

**Orient to Geometry**

Places the label by snapping to a geometry. The label is placed rotated
to the direction the geometry is snapped to. If no geometry is snapped
to, placement is at 0 degrees rotation.

**Place along arc**.

Select to place curved label where the curvature of the text string is
defined by a user-defined three-point arc. To place the text string, you
digitize three points to define the curvature of the arc. Upon defining
the third data point, the label will be floating and oriented along the
curvature of the arc. Place a fourth point to place the label. You can
also optionally modify the character spacing to expand or retract the
text string. If you need to control spacing, you can use the mouse wheel
or (+) and (--) keys after the second click to increase or decrease the
character spacing. Using this mode generates a composite text
collection, which lets other parts of the software recognize the
resulting multi-part text as a single composite string rather than
individual characters.

**Place along existing geometry**

Select to place a label along an existing geometry. To place the label,
type a single-line text, and then select a linear, area, or compound
geometry. You can control the distance of the label from the geometry
and the spacing of the characters, and influence the smoothness of the
flow of the text. Move the cursor above or below the geometry to get the
appropriate offset distance from the geometry, increasing the
inter-character spacing by using the mouse wheel or (+) and (--)
keys. Tune the resulting text pattern by changing the vertical offset or
by using the down arrow key. Click on the map window or type the
location coordinates to place the text. Using this mode generates a
composite text collection, which lets other parts of the software
recognize the resulting multi-part text as a single composite string
rather than individual characters.

**Override style**

Select to enable instance-based label symbology. By default, placed
labels rely on the style definition parameters defined in the legend
when displaying the label in the map window. You can override these
parameters on individual label instances (instance-based symbology) by
checking the **Override style** check box and defining the appropriate
label symbology. When the **Override style** check box is checked, the
entire text string will display using the defined format (**bold,
italic, or underline**), **color**, **size**, and **font**. To change
instance-based text symbology, you need to use the **Edit Text**
command.
