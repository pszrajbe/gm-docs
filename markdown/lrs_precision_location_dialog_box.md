## LRS Precision Location Dialog Box {#t131771 .heading2}

This dialog box, accessed from the **[LRS Precision
Location](working_with_the_lrs_precision_location_command.htm "Working with the LRS Precision Location Command"){#h131768
.jumptemplate target="_self"}** command, provides the settings for
determining the LRS position of a point on a map and/or to find a
resultant point on a map corresponding to a LRS position that you enter.

##### Dialog Box Options {#dialog-box-options .heading5}

**LRS definition**

**LRS features or Marker/Node features**

Using the drop-down list, select the appropriate linear network feature
class, category, or query.  If the selected LRS feature is a Display LRM
query that supports external measure or datum-based markers, a text box
that contains the Marker feature class name in read-only mode  is
displayed on the dialog box instead of on the drop-down list.

**LRS model**

Select the appropriate model from the drop-down list, which displays the
available LRS models for the selected feature classes.

**Properties**

Click to open the **[LRS
Properties](lrs_properties_dialog_box.htm "LRS Properties Dialog Box"){#h131766
.jumptemplate target="_self"}** [dialog
box](lrs_properties_dialog_box.htm "LRS Properties Dialog Box"){#h131766_2
.jumptemplate target="_self"} and to select the **Primary**,
**Secondary**, **Tertiary**, and **Quaternary** keys of the LRS feature
class for as many keys as you use.  You can also set the unit of measure
for the LRS feature class and the LRS definition fields.

**Marker features**

Select the appropriate marker features from the drop-down list.  This
field is enabled when the LRS Measure With External Measure markers or
the LRS Duration With External Measure markers option is selected as the
LRS Model.

**Properties**

Click to open the **[Marker
Properties](marker_properties_dialog_box.htm "Marker Properties Dialog Box"){#h131772
.jumptemplate target="_self"}** [dialog
box](marker_properties_dialog_box.htm "Marker Properties Dialog Box"){#h131772_2
.jumptemplate target="_self"} or the **[Node
Properties](node_properties_dialog_box.htm "Node Properties Dialog Box"){#h131774
.jumptemplate target="_self"}** [dialog
box](node_properties_dialog_box.htm "Node Properties Dialog Box"){#h131774_2
.jumptemplate target="_self"}.

**Marker measure options for Readout**

**Positive or negative offset from nearest marker**

Select this option to set the marker measure as a positive or negative
offset from the nearest marker.  This is the default option.

**Positive offset only**

Select this option to set the marker measure as only a positive offset
from the nearest marker.

**Fields size**

**LRS Keys Field**

To override the default setting, select one of the predefined sizes for
the LRS Keys field from the drop-down list.

**Measures and Markers Field**

To override the default setting, select one of the predefined sizes for
the Measures and Markers field from the drop-down list.

**Point style settings**

**Display point on mouse move**

Check this box to display a point when moving the mouse.  The associated
**Style** button is enabled when you check this box, and it shows the
default point style.  Click the **Style** button to change the default
point style.

**Display point on mouse click**

Check this box to display a point on mouse click.  The associated
**Style** button is enabled when you check this box, and it shows the
default point style.  Click the **Style** button to change the default
point style.

**Display point on key-in**

Check this box to display a point on key-in.  The associated **Style**
button is enabled when you check this box, and it shows the default
point style.  Click the **Style** button to change the default point
style.

**Readout options on mouse click**

**Display Readout dialog for multiple LRS features**

Check this box to display the **[LRS
Readout](lrs_readout_dialog_box.htm "LRS Readout Dialog Box"){#h131776
.jumptemplate target="_self"}** dialog box when then **Update LRS
position on click** option is selected and a mouse click in the map
window has located more than one point or multiple LRS features within
the tolerance zone at the specified point on the map.

**Display errors**

Check this box to display readout errors when the mouse is clicked in
the map window.
