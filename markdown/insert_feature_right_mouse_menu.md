## Insert Feature Right-Click Menu {#t130947 .heading2}

This pop-up menu appears when you right click while the **[Insert
Feature](inserting_a_feature_using_a_map_pro.htm "Inserting a Feature Using a Map Window"){#h130928
.jumptemplate target="_self"}** command is active. Several options are
available from this menu, including construction aids that suspend the
current placement mode while the next vertex is placed (using the
selected construction aid). Once the next vertex is placed, the current
placement mode resumes. When this menu is displayed, dynamics and
autopan are suspended. Select a menu entry or press ESC to dismiss the
menu and to return to dynamics.

### Menu Options {#menu-options .heading3}

**End Feature**

Like a double click, completes a feature.

**Cancel Feature**

Like ESC, allows you to cancel the feature currently being digitized, or
if no feature is currently being digitized, allows you to cancel the
**Insert Feature** command.

**Select Feature Class**

Allows you to click on a feature in the map window to select another
feature class to place while in the command.  Once a feature is
selected, the **Feature selection** text box on the **Insert Feature**
dockable control will show the feature class of the selected feature and
the command will start at the beginning of digitizing a new feature.

**Remove Last Vertex**

Select to remove the last vertex from the current digitization.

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
that lies on a line that is tangent to the previous segment.  By
default, the **Arc Tangency Constraint** is on, indicating the arc
tangency state when the **Insert Feature** command is started the very
first time.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} If the **Arc Tangency Constraint**
is on, the last lock button on the **Arc Placement** dockable control is
disabled because the direction parameter of the arc conflicts with the
Tangency constraint, and you cannot honor both the Tangency constraint
and a locked arc direction parameter, such as start radial.  In this
case, the **Arc Tangency Constraint** takes precedence, which is why the
last lock for arc direction is disabled when this constraint is turned
on.  The arc direction lock is enabled automatically if you turn the
**Arc Tangency Constraint** off.

**Segment Length Constraint**

Select to confine the next point to the distance defined by the segment
length constraint, but in the direction of the point returned by the
construction aid.  When you select this constraint, the **Segment Length
Constraint** dockable control appears allowing you to type the segment
length.  Enter a value in this field to place features by length.  When
the **Lock** check box on the dockable control is unchecked, the
**Length** field is disabled and is updated dynamically with the length
of the dynamically constructed segment.  When **Lock** is checked, the
**Length** field is enabled so that you can enter a valid value. The
field is then locked in the current value, and the dynamically
constructed segment is constructed and displayed with the locked length.
 (The **Lock** check box enables the **Length** field so that you can
type a valid value for placing features by length.  Uncheck this check
box to disable the **Length** field.)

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
