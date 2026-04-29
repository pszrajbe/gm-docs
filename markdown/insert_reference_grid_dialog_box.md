## Insert Reference Grid Dialog Box {#t132927 .heading2}

**(Layout Window Only)**

Using the **Layout \> Composition \> Grids and Index \>** **[Insert
Reference
Grid](inserting_a_reference_grid.htm "Inserting a Reference Grid"){#h132244
.jumptemplate target="_self"}** command and this dialog box, you can
place a reference grid on a map in the layout window.  Use this dialog
box to place labels for the grid and to define grid intervals, the
origin of the grid, and whether a border will be displayed and its
style.

### Dialog Box Options {#dialog-box-options .heading3}

**Intervals defined by**

**Number of rows and columns**

Select to specify the number of the grid squares (intervals) by defining
the number of rows and columns.  This is the default setting.

**Paper units**

Select to specify the size of the grid squares by height and width in
paper units.  The units are based on the current setting defined for the
**Distance** unit on the **Layout** tab of the **Options** dialog box
(for example, mm, cm, and in).

**Ground units (projected)**

Select to specify the size of the grid squares by height and width in
projected ground units.  The default origin for the projected ground
units is the value corresponding to the upper-left corner of the map.
 The values will be Easting and Northing with the appropriate units.
 The units are based on the current setting defined on the **Layout**
tab of the **Options** dialog box

When switching between intervals, the current value will be converted to
the new interval unit selected. For example, if the current interval is
Number of rows and columns where there are five rows and five columns
defined, and you switch to Paper units, the paper unit interval will
display values that will produce a grid that has five rows and five
columns, where the size or interval is expressed in Paper units. The
same is true when switching to Ground units. However, when switching
from Paper units or Ground units to Number of rows and columns, the
converted row and column value will be equivalent to the nearest integer
interval, as the Number of rows and columns cannot be defined as
non-integer values.

**Interval value**

**Columns/X-Axis/Easting**

Key in the interval value for Columns/X-Axis/Easting.

**Rows/Y-Axis/Northing**

Key in the interval value for Rows/Y-Axis/Northing.

**Origin (upper-left corner)**

The default origin is the value corresponding to the upper-left corner
of the selected map, but you can specify a different origin.  This
option is only enabled if the interval is defined in ground units.

**Easting**

Key in the Easting coordinates for the upper-left corner of the grid.

**Northing**

Key in the Northing coordinate for the upper-left corner of the grid.

**Grid lines**

**Place border**

Select to specify that a border will be placed around the grid.

**Place grid lines**

Select to specify that grid lines will be placed.

**Color**

Select these buttons to open the
**[Color](color_dialog_box.htm "Color Dialog Box"){#h130902
.jumptemplate target="_self"}** dialog box and to set the line color for
the border or the grid lines.

**Line style**

Select these buttons to set the line style for the border or the grid
lines.

**Line width**

Select these buttons to set the line width for the border or the grid
lines.

**Labels**

**Start letter**

Enter the starting letter for the letter labels on the grid.  The
collating sequence defaults to the English (or the localized language),
for example,  A, B, \...Z; AA, BB, ...ZZ; and AAA, BBB, ...ZZZ.

**Start number**

Enter a starting number for the number labels on the grid.

**Font**

Select to open the
**[Font](font_dialog_box.htm "Font Dialog Box"){#h131083 .jumptemplate
target="_self"}** dialog box and to set the font for the labels.

**Horizontal letters and vertical numbers**

Select to specify that the letters for the grid will be placed
horizontally along the top and bottom and that the numbers will be
placed vertically along each side of the grid.

**Horizontal numbers and vertical letters**

Select to specify that the numbers for the grid will be placed
horizontally along the top and bottom and that the letters will be
placed vertically along each side of the grid.

**Position**

Select the position of the labels from the drop-down list.  You may
place labels inside the border or outside the border.

**Distance from border**

Key in the distance from the border that labels will be placed.  The
distance entered must be a positive value.  The distance unit is based
on the current setting defined for the **Distance** unit on the
**Layout** tab on the **Options** dialog box (for example, mm, cm, and
in).
