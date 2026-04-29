## Dash Line Style Tab {#t996798 .heading2}

The **Dash Line Style** tab of the **[Style
Properties](style_properties_dialog_box.htm "Style Properties Dialog Box"){#h130998
.jumptemplate target="_self"}** [dialog
box](style_properties_dialog_box.htm "Style Properties Dialog Box"){#h130998_2
.jumptemplate target="_self"} allows you to view and define properties
of a dash line style.  A dash line style type is of the line style
class.

For more information on the **Advanced** tab, see the
**[Advanced](advanced_tab_style_properties.htm "Advanced Tab (Style Properties)"){#h131006
.jumptemplate target="_self"}** [Tab (Style
Properties)](advanced_tab_style_properties.htm "Advanced Tab (Style Properties)"){#h131006_2
.jumptemplate target="_self"} topic.

### Tab Options {#tab-options .heading3}

**Sequence length**

Specify the length of a repeatable sequence of dashes and points. Gaps
in the sequence are defined by the positions of the dashes/points and
the length of the sequence. The value must be greater than 0.

**Dashes**

The Dashes grid contains one or more rows each containing a style
definition, a set of start and end segments, and an offset. The style
definition and offset will be applied to each segment defined in the
same row. To create a dash line style with multiple dash definitions,
add a row for each one and provide a unique style definition, segments,
and offset for each one. To remove or reorder dash definitions, use the
X and up/down arrow buttons to the right of the grid.

- **Style**

Specify the [style definition used to draw a dash
segment](998062.htm "Dashed Line Style Properties Dialog Box"){#h998065
.jumptemplate target="_self"} or set of dash segments.

- **Segments**

Defines a set of start and end segments. A dash segment is defined by a
pair of values where the first value must be less than or equal to the
second value. If the first value equals the second value, then a dot is
the result. The length of a dash is determined by second value minus
first value. If multiple segments from the same row overlap, then the
segments will be merged into one segment. The first value of the pair of
values defining a dash segment must be in the range of 0 to less than
SequenceLength. The second value in the pair must be within the range
from first value to 2 \* SequenceLength.

A dash segment may extend beyond the SequenceLength. SequenceLength and
dash segments are used together to know how to piece consecutive
renderings of a sequence together into a seamless / continuous rendering
along the geometry.

- **Offset**

Specifies an offset distance to the right or left of the linear geometry
(interior or exterior for a boundary) for placement of dashes. A
positive number indicates an offset to the right of linear geometry or
to the exterior of an area boundary, a negative number indicates an
offset to the left of linear geometry or to the interior of an area
boundary.

**Points**

The Points grid contains one or more rows each containing a style
definition, a set of point positions, and an offset. The style
definition and offset will be applied to each point position defined in
the same row. To create a dash line style with multiple point
definitions, add a row for each one and provide a unique style
definition positions, and offset for each one.

- **Style**

Specify the style definition used to draw a point or set of points.

- **Positions**

Specify point positions as a distance from the start of the sequence.
Each position value must be in the range of 0 to less than
SequenceLength. If the value is less than 0, it will be treated as 0. If
the value is greater than or equal to the SequenceLength, then it will
be treated as 0.

- **Offset**

Specifies an offset distance to the right or left of the linear geometry
(interior or exterior for a boundary) for placement of points. A
positive number indicates an offset to the right of linear geometry or
to the exterior of an area boundary, a negative number indicates an
offset to the left of linear geometry or to the interior of an area
boundary.

**Resizable sequence**

Check this box to apply resizing properties to the dash line style
sequence.

**Sequence position**

- **Position at start**

Specify the position along the sequence for the start of the line. This
property only applies if resizable sequence is checked.

- **Position at end**

Specify the position along the sequence for the end of the line. This
property only applies if resizable sequence is checked.

- **At vertex**

Defines the position within the sequence that a vertex will fall if it
is within the VertexAngle tolerance. The SequencePositionAtVertex value
must be in the range of 0 to the total length of the sequence. If the
value is less than 0, it will be treated as 0. If the value is greater
than the total sequence length, it will be treated as 0. If the
VertexPosition is NULL or Nothing, it will be treated as 0. This
property only applies if the ResizingType property is set to be
resizable.

- **With angle**

Specifies an angle to be used to determine whether a sequence break
should occur at an interior vertex or not. The value is given in
degrees. If the value is 0, then every vertex (not including the
beginning and ending vertex) will define a sequence break. If greater
than 0, then the angle of the bend in the line must be greater than or
equal to the specified angle for a sequence break to occur. The position
along the sequence where a vertex sequence break can occur is defined by
the VertexPosition property.

**Offset**

Check this check box to set the offset of the drawing of the line
relative to the actual geometry of the line.  The line drawn may be
offset to the left or right of the actual geometry (inside or outside
for an area boundary) by a distance specified in the **Offset distance**
text box.   Use the **Left** and **Right** option buttons to specify the
offset side.  The default setting of the **Offset** check box is
unchecked.

- **Offset distance**

Displays and allows you to type the offset distance of the line feature
from its original placement.  This text box is enabled when the
**Offset** check box is checked.  Only positive values are accepted.
 The units of measure are in linear size units.  The default distance is
0.0.
