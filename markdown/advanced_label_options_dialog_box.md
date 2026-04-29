## Advanced Label Options Dialog Box {#t132321 .heading2}

The **Advanced Label Options** dialog box allows you to define advanced
label formatting options.  The style, format, and placement options on
this dialog box vary for Geographic labels and for Projection labels.
 The dialog box title will also vary depending on which tab on the
**Insert Cartographic Grid** dialog box
(**[Neatline](neatline_tab_(cartographic_grid).htm "Neatline Tab (Cartographic Grid)"){#h132318
.jumptemplate target="_self"}**,
**[Grid](grid_tab_cartographic_grid.htm "Grid Tab (Cartographic Grid)"){#h132322
.jumptemplate target="_self"}**, or **[Ticks and
Crosses](ticks_and_crosses_tab.htm "Ticks and Crosses Tab (Cartographic Grid)"){#h132324
.jumptemplate target="_self"}**) it was accessed from.

### Dialog Box Options {#dialog-box-options .heading3}

**Style**

Select a style for the labels.  The style options vary depending upon
whether the coordinate space type is defined as Projection or
Geographic.

**Format**

**Precision**

Select the precision format for how decimal places are defined.  The
default value is 1 (meaning that by default, no decimal point or
precision will appear in labels).  You may select one of the precision
options to override the default setting.

**Include units (Project Neatline Type)**

Select to append the projection units to the labels.  (The default is
unchecked.)

**Include hemisphere (Geographic Neatline Type)**

Select to include the hemisphere in the label.  (The default is
unchecked.)  When checked, the **Prefix** and **Suffix** options are
enabled.  The default is **Suffix**. The Geographic hemisphere label is
based on the Geographic positive axes setting on the **Units and Formats
([Units and Formats Tab in GeoMedia Professional and GeoMedia
Advantage](units_and_formats_tab_gmp.htm "Units and Formats Tab in GeoMedia Professional and GeoMedia Advantage"){#h130833
.jumptemplate target="_self"}, [Units and Formats Tab in GeoMedia
Essentials and GeoMedia
Viewer](units_and_formats_tab_gmv.htm "Units and Formats Tab in GeoMedia Essentials and GeoMedia Viewer"){#h130833
.jumptemplate target="_self"})** tab of the **GeoWorkspace**
**Coordinate System** dialog box. Example without hemisphere:
 -30:00:00.  Example with prefix hemisphere:  W30:00:00.

**Include positive axis (Projection Neatline Type)**

Select to include the positive axis. (The default is unchecked.)  When
selected, the **Prefix** and **Suffix** options are enabled.  The
default is **Suffix**.  The negative or positive projected labels will
be placed with a positive axis identifier based on the Projection
positive axes setting on the **Units and Formats ([Units and Formats Tab
in GeoMedia Professional and GeoMedia
Advantage](units_and_formats_tab_gmp.htm "Units and Formats Tab in GeoMedia Professional and GeoMedia Advantage"){#h130833_2
.jumptemplate target="_self"}, [Units and Formats Tab in GeoMedia
Essentials and GeoMedia
Viewer](units_and_formats_tab_gmv.htm "Units and Formats Tab in GeoMedia Essentials and GeoMedia Viewer"){#h130833_2
.jumptemplate target="_self"})** tab of the **GeoWorkspace Coordinate
System** dialog box. Example without positive axis:  1500000.  Example
with prefix positive axis:  N1500000.

**Prefix**

When selected, the hemisphere or positive axis is appended to the
beginning of the label.

**Suffix**

When selected, the hemisphere or positive axis is appended to the end of
the label.

**Placement**

**Relative to neatline/gridline/tick**

Specify the placement of the labels relative to the neatline for corner
labels and relative to the grid line or tick for edge labels using the
**Position** and **Offset** options.

**Position**

For label placement relative to the neatline, specify that the label is
to be **Inside neatline** or **Outside neatline**.  The default is
**Outside neatline**.  For label placement relative to the grid line or
tick, specify that the label is to be **Above**, **Below**, or
**Center**. The default is **Center**. This option is only available on
edge labels for grid lines and ticks and crosses, and is only enabled
when the label orientation is defined as **Perpendicular**. When
**Center** is selected, labels will be centered on the coordinate being
labeled.  When **Above** is selected, labels will be placed above the
coordinate on the west and east edges and to the left on the north and
south edges.  When **Below** is selected, labels will be placed below
the coordinate on the west and east edges and to the right on the north
and south edges.

**Offset**

Specify the offset relative to the neatline, grid, or tick.  The default
distance for neatline and grid labels is equal to the font size selected
for the label.  The default distance for tick and cross labels is based
on the tick placement **Position** setting.  If the **Position** setting
is **Inside neatline**, the default distance is equal to the font size
setting.  If the tick placement **Position** setting is **Outside
neatline**, the default distance will be equal to the tick length plus
the font size setting.  The units and precision for distance are
obtained from the current distance and precision settings in the
**Units** group on the **Layout** tab of the **Options** dialog box.
 This option is not enabled when the **Position** option is set to
**Center**.

**Place labels along**

Specify which side of the neatline to label:  **Top**, **Bottom**,
**Left**, or **Right**. The default for all options is that they be
checked.
