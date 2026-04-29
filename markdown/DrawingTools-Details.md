##### Edit Window - Drawing Tools {#t371121 .heading5}

The Edit window drawing tools are used to modify a grid layer by
marking, tracing, erasing, filling, or editing single cells or groups of
cells.

These tools alter the value and color of the cell(s) to which they are
applied. Before the drawing tools can be used, the drawing value and
color must be set.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} The drawing tools work only at
zoom levels of 1:1 or greater.

![](o368283.png){#f368283 .hgdalloutputslinkedgeomediatemplate
height="321" width="736" vspace="0" hspace="0" align="bottom"
border="0"}

+--------------------------------------+-----------------------+---------------------------------------------------------------+
| Tool Icon                            | Name                  | Description                                                   |
+--------------------------------------+-----------------------+---------------------------------------------------------------+
| ![](o368284.gif){#f368284            | **Drawing Value**     | The value typed into this field is entered into any grid      |
| .hgdalloutputslinkedgeomediatemplate |                       | cells marked by the drawing tools described below. Note that  |
| height="21" width="82" vspace="0"    |                       | a drawing tool must be selected before a value can be typed   |
| hspace="0" align="bottom"            |                       | into the field. The field accepts numeric values --- either   |
| border="0"}                          |                       | [fixed                                                        |
|                                      |                       | point](glossary.htm#o368992 "Fixed-Point Number"){#h369053    |
|                                      |                       | .jumptemplate target="_self"} or [floating                    |
|                                      |                       | point](glossary.htm#o368993 "Floating-Point Number"){#h369054 |
|                                      |                       | .jumptemplate target="_self"}, depending on the grid layer    |
|                                      |                       | type, and either positive or negative. The field will also    |
|                                      |                       | accept the text entry "VOID".\                                |
|                                      |                       | \                                                             |
|                                      |                       | Selecting a single cell with the **Select** tool changes the  |
|                                      |                       | drawing value and color to match the selected cell. If more   |
|                                      |                       | than one cell is selected at a time, the drawing value and    |
|                                      |                       | color will not change.                                        |
+--------------------------------------+-----------------------+---------------------------------------------------------------+
| ![](o368285.png){#f368285            | **Drawing Color**     | The current drawing color is displayed in this box. To change |
| .hgdalloutputslinkedgeomediatemplate |                       | the drawing color, open the color palette (shown below) by    |
| height="21" width="57" vspace="0"    |                       | clicking on the small arrow to the right of the color box.    |
| hspace="0" align="bottom"            |                       | The palette presents a selection of available colors. The     |
| border="0"}                          |                       | drawing color can be set either before or after the drawing   |
|                                      |                       | value is set.                                                 |
|                                      |                       |                                                               |
|                                      |                       | Selecting a single cell with the **Selection** tool changes   |
|                                      |                       | the drawing color and value to match the selected cell. If    |
|                                      |                       | more than one cell is selected at a time, the drawing color   |
|                                      |                       | and value will not change.                                    |
|                                      |                       |                                                               |
|                                      |                       | ![](o368263.png){#f368263                                     |
|                                      |                       | .hgdalloutputslinkedgeomediatemplate height="131" width="256" |
|                                      |                       | vspace="0" hspace="0" align="bottom" border="0"}              |
|                                      |                       |                                                               |
|                                      |                       | Click **Other** on the palette window to open the Color       |
|                                      |                       | Picker dialog box, in which colors can be precisely specified |
|                                      |                       | using RGB, HSL, or CMY values. **Other** also provides access |
|                                      |                       | to the system color chooser.                                  |
|                                      |                       |                                                               |
|                                      |                       | **Transparent** sets the drawing color to transparent. Zones  |
|                                      |                       | with transparent color setting do not obscure underlying      |
|                                      |                       | zones when one grid layer is displayed over another in the    |
|                                      |                       | GeoMedia map window.                                          |
+--------------------------------------+-----------------------+---------------------------------------------------------------+
| ![](o368286.png){#f368286            | **Pencil**            | The **Pencil** tool is used for marking one cell at a time or |
| .hgdalloutputslinkedgeomediatemplate |                       | for freehand drawing. To restrict the **Pencil** to drawing   |
| height="21" width="22" vspace="0"    |                       | vertical and horizontal lines only, press Shift before        |
| hspace="0" align="bottom"            |                       | clicking and dragging.                                        |
| border="0"}                          |                       |                                                               |
+--------------------------------------+-----------------------+---------------------------------------------------------------+
| ![](o368287.png){#f368287            | **Line**              | The **Line** tool is used for drawing straight segments       |
| .hgdalloutputslinkedgeomediatemplate |                       | between two points. To constrain the angle at which the line  |
| height="21" width="22" vspace="0"    |                       | is drawn, hold down the Shift key while drawing. This will    |
| hspace="0" align="bottom"            |                       | limit the **Line** tool to drawing in 45° increments from the |
| border="0"}                          |                       | vertical (e.g., 0°, 45°, 90°, 135°, etc.).                    |
+--------------------------------------+-----------------------+---------------------------------------------------------------+
| ![](o368288.png){#f368288            | **Polyline**          | The **Polyline** tool is used for drawing a sequence of       |
| .hgdalloutputslinkedgeomediatemplate |                       | connected straight-line segments (open polygons) between two  |
| height="21" width="22" vspace="0"    |                       | points. As with the **Line** tool, the angle that each line   |
| hspace="0" align="bottom"            |                       | segment is drawn at can be constrained by holding down the    |
| border="0"}                          |                       | Shift key while dragging out the line segment from the anchor |
|                                      |                       | point. This limits the **Polyline** tool to drawing in 45°    |
|                                      |                       | increments from the vertical (e.g., 0°, 45°, 90°, 135°,       |
|                                      |                       | etc.).                                                        |
+--------------------------------------+-----------------------+---------------------------------------------------------------+
| ![](o368289.png){#f368289            | **Polygon**           | The **Polygon** tool is used for drawing closed, filled       |
| .hgdalloutputslinkedgeomediatemplate |                       | polygons. Double-clicking on the last point of the polygon    |
| height="21" width="22" vspace="0"    |                       | draws a straight line from the first point, and fills the     |
| hspace="0" align="bottom"            |                       | polygon.                                                      |
| border="0"}                          |                       |                                                               |
+--------------------------------------+-----------------------+---------------------------------------------------------------+
| ![](o368290.png){#f368290            | **Paint Can**         | The **Paint Can** tool fills areas with identical adjacent    |
| .hgdalloutputslinkedgeomediatemplate |                       | values.                                                       |
| height="21" width="22" vspace="0"    |                       |                                                               |
| hspace="0" align="bottom"            |                       |                                                               |
| border="0"}                          |                       |                                                               |
+--------------------------------------+-----------------------+---------------------------------------------------------------+
| ![](o368291.png){#f368291            | **Eye Dropper**       | The **Eye Dropper** is used to modify the Drawing Color and   |
| .hgdalloutputslinkedgeomediatemplate |                       | Drawing Value. Clicking the left mouse button places the      |
| height="21" width="22" vspace="0"    |                       | Drawing Color and Drawing Value of the grid cell beneath the  |
| hspace="0" align="bottom"            |                       | mouse pointer into the Tool bar Drawing Color and Drawing     |
| border="0"}                          |                       | Value fields.                                                 |
+--------------------------------------+-----------------------+---------------------------------------------------------------+
