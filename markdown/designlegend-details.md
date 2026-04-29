#### Design Legend {#t367327 .heading4}

On the **Grid** tab, in the **Utilities** panel, click **Grid \> Design
Legend.**

The **Design Legend** command is used to create legends and save the
associated colors. For example, the **Design Legend** command can be
used to create a legend with a specific value range (0 to 100),
increment (0.25), and colors (red through green); this information can
then be output to an XML color template file and used to color grid
layers with similar legends.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

- Layers sharing legends should have the same precision (whole unit,
  tenth of a unit, 1/100).
- Each layer will need be selected and have the legend XML loaded and
  saved.

DEMs are typically packaged as single files of specific size (for
example, 1200 Rows by 1200 Columns). These files can be bulk loaded
using the **Import Multiple files** option in the **[Import
Files](importfile-details.htm "Import Files Overview"){#h367430
.jumptemplate target="_self"}** command.

When these types of files are imported they are typically placed into a
single Study Area. However, these files are placed as a collection of
individual layers with a default color sequence applied. Since the
default color sequence is applied individually to each layer in the
collection, the overall appearance of the layers when viewed together
does not appear uniform.

![](o368041.png){#f368041 .hgdalloutputslinkedgeomediatemplate
height="233" width="193" vspace="0" hspace="0" align="bottom"
border="0"}

In the example provided above, the dynamic ranges for each of the layers
are: Q1: 366.0 to 840.5; Q2: 366.0 to 412.1; Q3: 207.7 to 1038.0; and
Q4: 534.1 to 1524.0. With this scenario, it would be very difficult to
apply a uniform color sequence to the individual files using the
coloring facilities in the **View Legend** command.

The **Design Legend** command can be used to quickly solve this problem,
as it can be used to create and save color sequences for a user defined
range of data values.  As noted above, the problem in this instance is
that the dynamic range of each layer does not constitute the dynamic
range of the entire collection layers (i.e. 207.0 to 1524.0).

Use the **Design Legend** command to create an XML file that contains
information to color data starting at 207 through to 1524. With this,
the resulting XML file can be applied to each layer in the collection,
thereby applying a color sequence that is uniformly applied across the
collections of layers.

![](o368042.png){#f368042 .hgdalloutputslinkedgeomediatemplate
height="231" width="188" vspace="0" hspace="0" align="bottom"
border="0"}

### Input {#input .heading3}

The **Design Legend** command has no direct input; however, an XML color
template file can be loaded to color the legend zones. Loading a
pre-existing XML file will update the current legend to match the color
contents of the selected XML file.

### Results {#results .heading3}

An XML color template file in UTF-8 format.

### Details {#details .heading3}

**Legend**

The Legend control displays legend entries, one for each zone or group
of zones in the grid layer. A color entry ties the information in a
legend entry to the corresponding zone color in the grid layer.  The
Legend control can also be used to temporarily group zone values for
visualization purposes.

If you right click in the Legend area, a right-click menu displays the
following options:

**Change color(s)**

This right-click menu option is available when one or more legend
entries is selected.  It invokes the Color Picker dialog box that allows
the user to change the color of the selected legend zone(s) to a single
color.

**Change sequence**

This right-click menu option is available when two or more legend
entries are selected.  It invokes the Color Sequence dialog box that
allows the user to change the colors of the selected legend zones to a
sequence of colors.

**Zone details**

**Minimum value**

Specify the minimum value for the legend (negative values are
permitted).

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} This value has to be less than the
maximum value.

**Maximum value**

Specify the maximum value for the legend (negative values are
permitted).

![light_bulb_icon](light_bulb_icon.png){#f769381_2
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} This value has to be greater then
the minimum value.

**Increment**

Specify the precision for the legend (i.e. 0.01 would result in 1.00,
1.01, 1.02, etc., and 0.25 would result in 1.25, 1.50, 1.75, etc.).

![light_bulb_icon](light_bulb_icon.png){#f769381_3
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} Fixed point or floating point
values are permitted.

**Include VOID zone**

Specify a VOID flag. A checked entry will insert a VOID zone and an
unchecked entry will remove a VOID zone.

**Zone count**

Display the number of unique zones within the current legend. This value
will update automatically as parameters are modified.

**Load**

Loads a pre-existing XML file. Loading a pre-existing file will update
the current legend to match the contents of the selected XML file.

**Save As**

Specify the name and location for saving an XML file.

[Design Legend
Examples](design_legend_examples.htm "Design Legend Examples"){#h368043
.jumptemplate target="_self"}
