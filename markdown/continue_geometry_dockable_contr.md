## Continue Geometry Dockable Control {#t131160 .heading2}

### Options {#options .heading3}

**Feature selection**

Displays the [feature
class](javascript:toggleInline('130930') "feature class"){#h130930
.expandinginlinetemplate target="_self"}[ The classification to which
each instance of a feature is assigned. For example, a data set
generally consists of several feature classes, such as roads, bridges,
schools, and churches.]{#d130930 .expandinginline style="display:none"}
of the feature to be continued. (This is a read-only field.)

**Geometry type**

For point, linear, and area feature classes, displays the geometry type
of the selected feature. The buttons are disabled unless it is a
compound feature class. In that case, all buttons are enabled for you to
specify the type of geometry that you want to place for the compound
feature class.

**Point**

Specifies that the feature class selected is point geometry, or if
compound, that you want to place [point
geometry](javascript:toggleInline('131091') "point geometry"){#h131091
.expandinginlinetemplate target="_self"}[ A single dot on a map that
represents the location of a feature.]{#d131091 .expandinginline
style="display:none"}.

**Line**

Specifies that the feature class selected is linear geometry, or if
compound, that you want to place [line
geometry](javascript:toggleInline('130914') "linear geometry"){#h130914
.expandinginlinetemplate target="_self"}[ A line on a map that
represents the location of a feature.]{#d130914 .expandinginline
style="display:none"}.

**Area**

Specifies that the feature class selected is an area geometry, or if
compound, that you want to place [area
geometry](161982.htm#o131094 "area geometry"){#h131093 .jumptemplate
target="_self"}.

**Placement mode**

Point features can be inserted using the following placement modes.  The
default mode is **Place at angle** with an angle of zero degrees (or the
equivalent in the current unit). These options are enabled only when a
point or compound feature class has been selected for inserting.

**Orient to geometry**

When selected, snapping to a feature places the point rotated to the
direction of the feature that it is snapped to. You can reverse the
direction of the point by pressing TAB.  (Shortcut key "SHIFT+G")

**Place at angle**

When selected, any oriented point is placed at the angle specified in
the angle text box.  (Shortcut key "SHIFT+A")

**Rotate dynamically**

When selected, you place a point with two clicks in the map window. The
first click places the point, while the second click determines the
rotation.  (Shortcut key "SHIFT+R")

Linear features can be inserted using the following placement modes:

**Point by point**

Select to place linear features in a point by point mode. (Shortcut key
"L")

**Two-point line**

Select to place a two-point line feature using two clicks without having
to double click to end the line.  In this mode, after placing a feature
with two clicks, you can continue to place additional features with
subsequent pairs of clicks.  Each instance placed in this mode is not
necessarily contiguous with the previous instance placed.   (Shortcut
key "W")

**Arc by Start, End, Point on edge**

Select to place arc geometry by entry in the following order: the arc
start point, the arc end point, and a point along the arc. (You can also
press A on the keyboard).  When you select this mode, the **[Arc
Placement](arc_placement_dockable_control.htm "Arc Placement Dockable Control"){#h131095
.jumptemplate target="_self"}** dockable control appears to allow you to
specify arc placement parameters.  (Shortcut key "A")

**Arc by Start, Point on edge, End**

Select to place arc geometry by entry in the following order: the arc
start point, a point along the arc, and the arc end point. (You can also
press R on the keyboard).  When you select this mode, the **[Arc
Placement](arc_placement_dockable_control.htm "Arc Placement Dockable Control"){#h131095_2
.jumptemplate target="_self"}** dockable control appears to allow you to
specify arc placement parameters.  (Shortcut key "R")

**Arc by center**

Select to place an arc by specifying the arc center and other arc
parameters, such as radius and sweep angle.  When you select this mode,
the **[Arc
Placement](arc_placement_dockable_control.htm "Arc Placement Dockable Control"){#h131095_3
.jumptemplate target="_self"}** dockable control appears to allow you to
specify arc placement parameters.  (Shortcut key "C")

Area features can be inserted using the following placement modes:

**Point by point**

Select to place linear features in a point by point mode. (Shortcut key
"L")

**Place by rectangle**

Select to place a rectangular-shaped polygon feature using two clicks,
specifying two diagonally opposite corners of the rectangle.  the Delta
X and Delta Y construction aid can be used before the second click to
allow you to type the width and height of the rectangle.  (Shortcut key
"E")

**Place by rotated rectangle**

Select to place a rotated rectangular-shaped polygon feature using three
clicks.  The first click defines the anchor corner point of the
rectangle. The second click defines the rotation angle of the rectangle
and an adjacent corner point of the rectangle.  The third click defines
the corner point of the rectangle, which is diagonally opposite to the
point placed with the first click.  (The point at the third click
location defines the edge that is perpendicular to the first two edges.)
 The construction aids and **Segment Length Constraint** can be used to
type in the rotation angle as well as the width and height of the
rectangle.  (Shortcut key "SHIFT+E")

**Place by circle**

Select to place a circle that is a composite polygon consisting of two
arcs.  (Shortcut key "SHIFT+C")

**Arc by Start, End, Point on edge**

Select to place arc geometry by entry in the following order: the arc
start point, the arc end point, and a point along the arc. (You can also
press A on the keyboard).  When you select this mode, the **[Arc
Placement](arc_placement_dockable_control.htm "Arc Placement Dockable Control"){#h131095_4
.jumptemplate target="_self"}** dockable control appears to allow you to
specify arc placement parameters.  (Shortcut key "A")

**Arc by Start, Point on edge, End**

Select to place arc geometry by entry in the following order: the arc
start point, a point along the arc, and the arc end point. (You can also
press R on the keyboard).  When you select this mode, the **[Arc
Placement](arc_placement_dockable_control.htm "Arc Placement Dockable Control"){#h131095_5
.jumptemplate target="_self"}** dockable control appears to allow you to
specify arc placement parameters.  (Shortcut key "R")

**Options**

Click to open the Options dialog box with the **[Placement and
Editing](placement_and_editing_tab.htm "Placement and Editing Tab"){#h130920
.jumptemplate target="_self"}** tab displayed, which allows you to set
the options for placement and editing.

**GeoWorkspace Coordinate System**

Click to open the **[GeoWorkspace Coordinate
System](geoworkspace_coordinate_system_d.htm "GeoWorkspace Coordinate System Dialog Box"){#h130808
.jumptemplate target="_self"}** dialog box, which allows you to set the
**Units and Formats** options for the GeoWorkspace coordinate system.
 These settings will effect the units and formats used by the various
construction aides.
