## Legend Properties Dialog Box (Layout) {#t132212 .heading2}

**(Layout Window Only)**

The **Legend Properties** dialog box and the dialog boxes accessed from
it let you review and customize some of the properties of the legend in
the layout window.   This dialog box is accessed by highlighting the
legend name (top node) in the treeview of the **[Insert
Legend](insert_legend_dialog_box.htm "Insert Legend Dialog Box"){#h132205
.jumptemplate target="_self"}** or **[Layout
Legend](layout_legend_properties_dialog_box.htm "Layout Legend Properties Dialog Box"){#h132209
.jumptemplate target="_self"}**
[](layout_legend_properties_dialog_box.htm "Layout Legend Properties Dialog Box"){#h132209_2
.jumptemplate target="_self"}
**[Properties](layout_legend_properties_dialog_box.htm "Layout Legend Properties Dialog Box"){#h132209_3
.jumptemplate target="_self"}** dialog boxes, and then by selecting the
**Properties** button.

### Dialog Box Options {#dialog-box-options .heading3}

**Display title in legend**

Specifies whether or not the legend title will be displayed.  (This
option is checked by default.)  When this option is not checked, the
treeview will still be displayed on the **Insert Legend** and **Layout
Legend Properties** dialog boxes, and it is still editable.

**Name**

Specify the title for the legend.  The default name is **Legend**.

**Font**

Select to open the
**[Font](font_dialog_box.htm "Font Dialog Box"){#h131083 .jumptemplate
target="_self"}** dialog box and to specify the font information of the
name used for the legend title.  The default font is Arial, 12 point,
Black, without bold, italic, or underline.

**Alignment**

Select one of these buttons (**Left justified**, **Centered**, or
**Right justified**) to specify the horizontal alignment for the legend
title relative to all of the columns in the legend.  The vertical
spacing of the legend title above the columns will be equal to the font
size of the name specified for the legend title.

**Columns**

**Number of columns**

Specify the number of columns in the treeview.  The default number is
one (1).  Increasing the number adds blank columns to the end of the
treeview.  Decreasing columns deletes the last columns and appends their
entries to the last column.

**Fixed width**

Select to indicate that the column width will be a fixed width,
producing equal width columns across the legend.  The default is for
this option to be unchecked.  When checked, the text box beside the
check box is enabled so that you can indicate the width of the legend
columns.  The value must be greater than zero (0).  The minimum column
width will be automatically calculated to determine the optimal width of
each column where the legend name text does not wrap, and unnecessary
space is not introduced at the end of each row.  The default width value
in the text box will be equal to the largest minimum column width found
for each column and will be expressed in units as defined by the
**Distance** setting on the **Layout** tab of the **Options** dialog
box.   When **Fixed width** is unchecked, the column widths will vary in
length based on the minimum column width calculated for each column.
 When **Fixed width** is checked, all column widths will be the same
based on your input.

**Column spacing**

Specify the spacing between columns.  Columns are made up of a
collection of rows where each row contains a legend key, its
corresponding text, and a space in between the two.  The value you enter
must be greater than zero (0).  The default value is based on the type
of unit specified by the **Distance** setting on the **Layout** tab of
the **Options** dialog box.  For inches, the default is 0.25, for
centimeters the default is 0.625, and for millimeters the default is
6.25.

**Legend entries**

**Graphic key defaults**

**Line:  Height**

Defines the default height of the keys used for all linear geometries.
 The default value is based on the type of unit specified by the
**Distance** setting on the **Layout** tab of the **Options** dialog
box.  For inches the default is 0.20, for centimeters it is 0.50, and
for millimeters the default is 5.00.  The value entered must be greater
than zero (0).

**Line:  Width**

Defines the default width of the keys used for all linear geometries.
 The default value is based on the type of unit specified by the
**Distance** setting on the **Layout** tab of the **Options** dialog
box. For inches the default is 0.50, for centimeters it is 1.25, and for
millimeters the default is 12.50.  The value entered must be greater
than zero (0).

**Line:  Shape**

Defines the available geometry shapes for linear keys.  Available
options from the drop-down list are **Curve**, **Horizontal**, and
**Zig- Zag**.  The default shape is horizontal.

**Preview**

Provides a preview of the default linear key definition, determined by
the **Height**, **Width**, and **Shape** selected.  The white background
in the preview illustrates the dimensions of the key.

**Area:  Height**

Defines the default height of the keys used for all area geometries.
 The default value is based on the type of unit specified by the
**Distance** setting on the **Layout** tab of the **Options** dialog
box.  For inches the default is 0.20, for centimeters it is 0.50, and
for millimeters the default is 5.00.  The value entered must be greater
than zero (0).

**Area:  Width**

Defines the default width of the keys used for all area geometries.  The
default value is based on the type of unit specified by the **Distance**
setting on the **Layout** tab of the **Options** dialog box.  For inches
the default is 0.50, for centimeters it is 1.25, and for millimeters the
default is 12.50.  The value entered must be greater than zero (0).

**Area:  Shape**

Defines the available geometry shapes for area keys.  Available options
from the drop-down list are **Rectangle**, **Manmade**, **Ellipse**,
**Lake/Pond**, and **Natural**. The default shape is rectangle.

**Preview**

Provides a preview of the default area key definition, determined by the
**Height**, **Width**, and **Shape** selected.  The white background in
the preview illustrates the dimensions of the key.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} Point and Text graphic key
defaults are individually calculated for each entry based on the size of
the feature defined in the map window.

**Names**

**Style:  Font**

Select to open the
**[Font](font_dialog_box.htm "Font Dialog Box"){#h131083_2 .jumptemplate
target="_self"}** dialog box and to specify the font information for the
name used for the legend entry name.  The default font is Arial, 10
point, Black, without bold, italic, or underline.

**Position:  Right of key**

Select to define placement of the legend entry names to be to the right
of their corresponding keys.

**Position:  Left of key**

Select to define placement of the legend entry names to be to the left
of their corresponding keys.

**Row spacing**

Defines the minimum distance between rows.  Rows will be evaluated by
row height, where the height of each row is determined by comparing the
height of the entry key versus the entry name.  The greater height
between the two determines the row height.  Row spacing is the distance
between the bottom of one row and the top of the row below.  The default
value is based on the type of unit specified by the **Distance** setting
on the **Layout** tab of the **Options** dialog box.  For inches the
default is 0.10, for centimeters it is 0.250, and for millimeters the
default is 2.50.  The value entered must be greater than or equal to
zero (0).

**Maintain uniform row height**

Select to specify that the distance between the rows will be a uniform
spacing.  This option is checked by default.  When checked, the spacing
of the rows will be based on a constant row height.  The row height used
will be based on the largest calculated row height found across all
entries in the treeview.  Individual keys and their corresponding names
will be centered within the row.  When this option is unchecked, the
spacing of the rows will be based on a variable row height.  Each row
will have a unique row height based on the height of its combined
key/entry combination.

**Save as Default**

Select to save the current settings on the **Legend Properties** dialog
as user preferences. These settings can then be used as the default
values for new layout legends as they are created by various commands
such as **Insert Legend** in the layout window.
