## Redigitize Geometry Right-Click Menu {#t131158 .heading2}

This pop-up menu appears when you right click while the **[Redigitize
Geometry](redigitizing_geometry.htm "Redigitizing Geometry in GeoMedia Professional and GeoMedia Advantage"){#h131125
.jumptemplate target="_self"}** command (GeoMedia Professional and
GeoMedia Advantage) is active. Various commands are available from this
menu, including temporary placement modes that suspend the current
placement mode while the next vertex is placed (using the selected
temporary placement mode). Once the next vertex is placed, the current
placement mode resumes. When this menu is displayed, dynamics and
autopan are suspended. Select a menu entry or press ESC to dismiss the
menu and return dynamics.

### Menu Options {#menu-options .heading3}

**End Feature**

Like a double click, completes a feature.

**Cancel Feature**

Like ESC, allows you to cancel the feature currently being digitized, or
if no feature is currently being digitized, allows you to cancel the
**Redigitize Geometry** command.

**Remove Last Vertex**

Select to remove the last vertex from the current digitization.

**Reverse Start, End points (J)**

Select to reverse the Start and End points for the current digitization.

**Highlight other segment (E)**

During digitization, by default, the longest portion of the geometry
from the Start point to End point is highlighted. Select \"**highlight
other segment\"** to highlight the other portion of the segment.

**\<Construction Aids\>**

A list of available construction aids for this command appears.  For
more information on these aids, see the [Using Construction
Aids](using_construction_aids.htm "Using Construction Aids in GeoMedia Professional and GeoMedia Advantage"){#h130942
.jumptemplate target="_self"} topic.

**Arc Tangency Constraint**

Allows you to digitize a line tangent to an arc and an arc tangent to a
line (or an arc).  Thus if a line and an arc or two arcs are
sequentially placed, they are tangent.  You can switch between the arc
tangency state (indicated by a check beside **Arc Tangency Constraint**
on this right-click menu) and the regular placement state (indicated by
no check beside **Arc Tangency Constraint**).  The **Arc Tangency
Constraint** may be useful in conjunction with a construction aid when
placing an arc that is tangent to the previous segment.  For example,
the construction aid can be used to determine an end point of an arc
that lies on a line that is tangent to the previous segment.

**Segment Length Constraint**

Select to confine the next point to the distance defined by the segment
length constraint, but in the direction of the point returned by the
construction aid.  When you select this constraint, the **Segment Length
Constraint** dockable control appears allowing you to type the segment
length.  Enter a value in this field to place features by length.  When
the **Lock** check box on the dockable control is unchecked, the
**Length** field is disabled and is updated dynamically with the length
of the dynamically constructed segment or arc.  When **Lock** is
checked, the **Length** field is enabled so that you can enter a valid
value. The field is then locked in the current value, and the
dynamically constructed segment or arc is constructed and displayed with
the locked length.  (The **Lock** check box enables the **Length** field
so that you can type a valid value for placing features by length.
 Uncheck this check box to disable the **Length** field.)

The **Segment Length Constraint** may be useful in conjunction with
construction aids that construct a point in some direction, such as the
**Azimuth**, **Bearing**, **Deflection Angle**, **Perpendicular From,**
**Perpendicular To**, and **Orthogonal** construction aids.

**Allow Snap to Same Feature**

Allows you to either enable or disable self snapping during placement,
as needed. The menu entry can either be checked (the default) or
unchecked. While hovering the mouse on the feature being digitized with
snap options ON, appropriate snap glyphs are shown in dynamics when this
menu option is checked, and no snap glyphs are shown when this menu
option is unchecked. While hovering the mouse on any existing feature
with snap options ON, appropriate snap glyphs are always shown
irrespective of whether this menu option is checked or unchecked.

 
