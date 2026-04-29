## Pattern Line Style Tab {#t131050 .heading2}

The **Pattern Line Style** tab of the **[Style
Properties](style_properties_dialog_box.htm "Style Properties Dialog Box"){#h130998
.jumptemplate target="_self"}** dialog box allows you to view and define
properties of a pattern line style.  A pattern line style type is of the
line style class.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} If a line is patterned in a 2D map
window, the line will be displayed as a solid line if a 3D map window is
displayed.

For more information on the **Advanced** tab, see the [Advanced Tab
(Style
Properties)](advanced_tab_style_properties.htm "Advanced Tab (Style Properties)"){#h131006
.jumptemplate target="_self"} topic.

### Tab Options {#tab-options .heading3}

**Point style**

Click to open a **Point Style** tab on the **Style Properties** dialog
box, from which you can define the point style characteristics.  The
location of this option varies depending on which product you are using.
For the GeoMedia Desktop tiers, this option is also available as a
common style property on the **[Select
Style](select_style_dialog_box.htm "Select Style Dialog Box"){#h130970
.jumptemplate target="_self"}** and
**[Styles](styles_dialog_box.htm "Styles Dialog Box"){#h131039
.jumptemplate target="_self"}** dialog boxes. For GeoMedia Viewer, this
option is also available as a common style property on the **[Select
Style](select_style_dialog_box.htm "Select Style Dialog Box"){#h130970_2
.jumptemplate target="_self"}** dialog box.

**Position of point style along line**

Select one or more of the following five options for how the pattern
elements described by the point style are to be placed along the line.
 Each option can be chosen independently, though they can affect one
another, especially when combining fixed options with the repeat option.

**Fix at start**

Select to cause the point style to be placed at the start of the line,
taking the insert definition into account.

**Fix at end**

Select to cause the point style to be placed at the end of the line,
taking the insert definition into account.

**Fix at center**

Select to cause the point style to be placed at the center (midpoint) of
the line.

**Fix at vertex with angle**

Select to cause the point style to be placed at each qualifying vertex
along the line, excluding the starting vertex and ending vertex.
 Qualifying vertices are those which capture a change in the direction
of the line that is greater than or equal to a user-defined angle
specified in degrees.

**Vertex angle**

Displays and allows you to type the angle to be used in conjunction with
**Fix at vertex with angle**.

**Repeat with spacing of**

Select to cause the point style to be placed repeatedly at a
user-defined spacing along the line, with the spacing entered in the
**Spacing** text box and given in the user-designated distance unit.
 For a new pattern line style, the value in the **Spacing** text box is
set to 0.0 mm by default.

**Adjust interval to produce even spacing**

Check this box to specify that the symbols are evenly spaced between
fixed locations.  For a new pattern line style, the check box is
unchecked and the interval spacing is not adjusted.

**Insets**

**Starting**

Specify the inset distance from the line start point.  For a new pattern
line style, the default is 0.0 mm.

**Ending**

Specify the inset distance from the line end point.  The inset from the
end of the line represents the last possible location for placing a
point.  For a new pattern line style, the default is 0.0 mm.

**Offset**

Check this check box to set the offset of the placement of the pattern
relative to the actual geometry of the line.  The offset may be to the
left or right of the actual geometry (inside or outside for an area
boundary) by a distance specified in the **Offset distance** text box.
  Use the **Left** and **Right** option buttons to specify the offset
side.  For a new pattern line style, the default setting of the
**Offset** check box is unchecked.

**Offset distance**

Displays and allows you to type the offset distance of the pattern from
its original placement.  This text box is enabled when the **Offset**
check box is checked.  Only positive values are accepted.  The units of
measure are in distance units.  For a new pattern line style, the
default distance is 0.0.
