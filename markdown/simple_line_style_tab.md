## Simple Line Style Tab {#t131044 .heading2}

The **Simple Line Style** tab of the **[Style
Properties](style_properties_dialog_box.htm "Style Properties Dialog Box"){#h130998
.jumptemplate target="_self"}** dialog box allows you to view and define
properties of a simple line style.  The simple line style type is of the
line style class.

For more information on the **Advanced** tab, see the [Advanced Tab
(Style
Properties)](advanced_tab_style_properties.htm "Advanced Tab (Style Properties)"){#h131006
.jumptemplate target="_self"} topic.

### Notes on Composite Linear Styles and Dash-Gap Sequences {#notes-on-composite-linear-styles-and-dash-gap-sequences .heading3}

A composite linear style definition is one that contains two or more
subordinate linear style definition elements.  When any two or more of
these subordinate elements involve either dash-gap sequences (any
non-solid Simple Line Style) or symbol spacing (any Pattern Line Style),
it can be important that the dashes, gaps, and symbols be placed
consistently relative to one another.  Correctly spacing these elements
produces complex lines which are commonly referred to as being *in
phase* or *synchronized*.

For composite linear styles composed of non-solid simple line styles,
GeoMedia's interpretation of the linear style definition requires that
the shortest dash length in any linear element be greater than or equal
to the width of that linear element.  Perceived errors in the way
composite linear style definitions are rendered are most commonly due to
the failure to take this requirement into consideration.  Specifically,
the following two cases lead to style definitions which may be perceived
as being incorrectly rendered:

- Use of style definitions (pre-defined or user-defined) that contain a
  *dot*. A dot is specified by a dash length of 0 (zero). However when
  drawn, it must be drawn with a length equal to the width specified for
  the linear element.  The difference between the dash-length
  specified (0) and the actual length used to render the dot (line
  width) may result in unexpected results when the linear style is
  rendered.
- Use of a dash length that is less than the line width.  Because dash
  caps are included in the total length of a dash, and because the
  length of a dash cap is half the width of the line, the minimum length
  for any dash is the length of two dash caps, or the line width.  

The use of explicit dash lengths (not zero-length dots) and dash lengths
greater than or equal to the width of the linear element will ensure
proper interpretation of composite linear style definitions.  Care must
also be taken when changing line widths -- such changes may cause dash
lengths to be less than the new line widths, resulting in the loss of
proper phasing.

### Tab Options {#tab-options .heading3}

**Color**

Click to open the
**[Color](color_dialog_box.htm "Color Dialog Box"){#h130902
.jumptemplate target="_self"}** dialog box and to select a color to be
displayed when the line is drawn.  When the color is defined for the
first time (for a new style or an existing style that did not have a
color defined), the default color is black.  Otherwise, it uses the
color defined with the style.  The location of this option varies
depending on which product you are using. For the GeoMedia Desktop
tiers, this option is also available as a common style property on the
**[Select
Style](select_style_dialog_box.htm "Select Style Dialog Box"){#h130970
.jumptemplate target="_self"}** and
**[Styles](styles_dialog_box.htm "Styles Dialog Box"){#h131039
.jumptemplate target="_self"}** dialog boxes. For GeoMedia Viewer, this
option is also available as a common style property on the **[Select
Style](select_style_dialog_box.htm "Select Style Dialog Box"){#h130970_2
.jumptemplate target="_self"}** dialog box.

**Translucency**

Type or use the up/down arrows to set the value of translucency to be
applied to the linear geometry.  This value is an integer between 0-100,
where the value of 0 indicates complete opacity, and the value of 100
indicates complete transparency.   The default value is 0.

**Width**

Displays the width of the line and allows you to type a new value or to
select one from the drop-down list.  For a new simple line style, the
width is set by an existing session preference.  If not found, the
default is .25 mm in paper space.  The units of measure applied to the
width value are the **Line width** units specified on the **[Style
Units](style_units_dialog_box.htm "Style Units Dialog Box"){#h131041
.jumptemplate target="_self"}** dialog box. The location of this option
varies depending on which product you are using. For GeoMedia and
GeoMedia Professional, this option is also available as a common style
property on the **[Select
Style](select_style_dialog_box.htm "Select Style Dialog Box"){#h130970_3
.jumptemplate target="_self"}** and
**[Styles](styles_dialog_box.htm "Styles Dialog Box"){#h131039_2
.jumptemplate target="_self"}** dialog boxes. For GeoMedia Viewer, this
option is also available as a common style property on the **[Select
Style](select_style_dialog_box.htm "Select Style Dialog Box"){#h130970_4
.jumptemplate target="_self"}** dialog box.

**Interior boundary tint**

This check box is available only when the simple line style is used with
the display of an area boundary.  Check this check box to specify that
the style\'s definition is aligned to the inside of the boundary.  When
the box is unchecked, the style\'s definition is aligned to the center
of the boundary.

**Line type**

Displays a list of predefined dash-gap styles and lets you select a line
type from a drop-down list.  The default line type is **Solid**.

**Dash-gap sequence**

Allows you to customize the dash-gap sequence.  If you selected a line
type other than **Custom**, this text box displays the dash-gap sequence
corresponding to the selected line type.  The default dash and gap
sequence is blank (solid).

**Dash-gap sequence proportional to width**

Check this check box to specify that the dash-gap sequence will remain
proportional as the width of the line is increased or decreased.  The
default setting for this check box is unchecked.

**Caps and joins**

**Start cap**

Displays the predefined cap styles that will be added to the start of a
line feature.  The default start cap is **Round**.  There are nine cap
choices (including **No cap**) in the drop-down list. The anchor choices
generate a cap that is proportionally larger than the width of the line,
forming a **knob** at the start or end of the line.

**End cap**

Displays the predefined cap styles that will be added to the end of a
line feature.  The default end cap is **Round**.  There are nine cap
choices (including **No cap**) in the drop-down list. The anchor choices
generate a cap that is proportionally larger than the width of the line,
forming a **knob** at the start or end of the line.

**Dash caps**

Displays the predefined cap style that will be added to the start and
end of a dash, excluding the caps that are added to the beginning and
end of a line feature.  The default dash cap is **Flat**.  There are
three predefined dash cap styles in the drop-down list: **Flat**,
**Round**, and **Triangle**. If the line type is solid, this field is
not enabled.

**Mid-line joins**

Displays the predefined mid-line join type that occurs at each
bend/vertex in a multi-vertex geometry.  The default is **Round**.
 There are three mid-line join types: **Round**, **Miter**, and
**Bevel**.

**Offset**

Check this check box to set the offset of the drawing of the line
relative to the actual geometry of the line.  The line drawn may be
offset to the left or right of the actual geometry (inside or outside
for an area boundary) by a distance specified in the **Offset distance**
text box.   Use the **Left** and **Right** option buttons to specify the
offset side.  The default setting of the **Offset** check box is
unchecked.

**Offset distance**

Displays and allows you to type the offset distance of the line feature
from its original placement.  This text box is enabled when the
**Offset** check box is checked.  Only positive values are accepted.
 The units of measure are in linear size units.  The default distance is
0.0.
