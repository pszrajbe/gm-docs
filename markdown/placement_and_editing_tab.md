## Placement and Editing Tab {#t130921 .heading2}

Controls settings for placement and editing.

### Tab Options {#tab-options .heading3}

**When snapping**

**Maintain coincidence**

Specifies that placement and editing commands will place vertices at
snap points for coincident features. A vertex is coincident with another
vertex if they share the same X, Y position, regardless of the Z value.
A line segment is coincident with another line segment if they share the
same vertex end points. When turned on, this option places, deletes, or
moves a vertex for all displayed and locatable geometry at the location
of the snap when any action occurs that involves snapping to another
geometry. When turned off, this option does not place, move, or delete
vertices for coincident point locations. This option also controls the
editing of coincident features. When turned on, any vertex edit will
affect all features coincident at the vertex. When turned off, only the
selected vertex will be affected. **Maintain coincidence** may be used
with point, linear, area, arc, and line geometries. This option can also
be accessed from the **Vector \>
[Options](options_toolbar.htm "Options Group in GeoMedia Professional and GeoMedia Advantage"){#h130922
.jumptemplate target="_self"}** group (GeoMedia Professional and
GeoMedia Advantage).

**Segment arcs when inserting vertex**

Specifies that when **Maintain coincidence** is selected and this option
is turned on, the placement and editing commands will insert a vertex at
the snap point of an arc, and the arc will be subdivided into two parts
at the snap point. The two arcs will still be part of the original
feature, but the feature is not split. A composite polyline formed by
the two new arcs replaces the original arc.

**Break linear features**

Specifies that placement and editing commands that use the break
capability will break a line feature in two at the snap point of another
feature. When this check box is selected, the **Break same feature class
only** and **Break all feature classes** options are enabled. The break
option can also be accessed from the **Vector \>
[Options](options_toolbar.htm "Options Group in GeoMedia Professional and GeoMedia Advantage"){#h130922_2
.jumptemplate target="_self"}** group (GeoMedia Professional and
GeoMedia Advantage).

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} Breaks work on any locatable
feature class from a writable warehouse. To break a feature, you must
snap to it. Linear features in geometry collections cannot be broken.

**Break same feature class only**

When selected, specifies that any placement or editing operation that
involves snapping to another feature will break only those coincident
line features belonging to the same feature class as the feature being
edited.

**Break all feature classes**

When selected, specifies that any placement or editing operation that
involves snapping to another feature will break features in all feature
classes coincident at the snap point.

**Use default height value instead of height at snap point during
placement**

When selected, specifies that the default height value will be used when
snapping instead of the height at the snap point.  See below for a
description of how to set the default height.

**Automatically add legend entries**

Select this option to specify that as features are created, if the
legend entry for the feature already exists but the display mode is off,
it will be turned on. If the entry does not exist, a new legend entry
will be created automatically.

**Copy attribute values from previous feature**

Select this option to specify that when two or more features in the same
feature class are placed successively using [Insert
Feature](inserting_a_feature_using_a_map_pro.htm "Inserting a Feature Using a Map Window"){#h130928
.jumptemplate target="_self"}, [Insert
Text](inserting_text.htm "Inserting Text"){#h131207 .jumptemplate
target="_self"}, or [Insert Interactive
Label](inserting_labels_interactively.htm "Inserting Labels Interactively in GeoMedia Professional"){#h131211
.jumptemplate target="_self"}, the attributes of the first feature are
initially copied to the subsequent feature placed.

**Display Properties dialog for new features**

Specifies that the
[Properties](properties_dialog_box.htm "Properties Dialog Box"){#h131215
.jumptemplate target="_self"} dialog box will open automatically for
attribution purposes when a new feature is created by a placement or
editing command, including features created by the break operation. This
option can also be accessed from the **Vector \>
[Options](options_toolbar.htm "Options Group in GeoMedia Professional and GeoMedia Advantage"){#h130922_3
.jumptemplate target="_self"}** group (GeoMedia Professional and
GeoMedia Advantage).

**Use existing geometry when digitizing**

Select this option, in conjunction with the snap tolerances (**Vector \>
SmartSnap Tolerances** in GeoMedia Professional and GeoMedia Advantage),
to use existing geometry when placing new features. This setting is
useful when two features share all or part of a boundary, because you
don't have to redigitize the entire boundary between features. You can
click two points along the existing geometry, and all the vertices
between those points are copied to the feature being placed. This
ensures clean data without slivers or gaps. You can only digitize one
feature at a time when using existing geometry. Using existing geometry
when digitizing works across multiple feature classes. A graphical
representation of the existing geometry appears. This option can also be
accessed from the **Vector \>
[Options](options_toolbar.htm "Options Group in GeoMedia Professional and GeoMedia Advantage"){#h130922_4
.jumptemplate target="_self"}** group (GeoMedia Professional and
GeoMedia Advantage).

**Stream tolerances**

**Distance**

Specifies the distance the cursor has to move before a new point is
sampled. This capability uses filters when you are stream digitizing.
Filtering is a line-smoothing function that eliminates insignificant
points or line segments. The valid range of numeric values is greater
than zero with no upper limit. The distance units available are the same
as those on the linear measurement on the Units and Formats ([Units and
Formats Tab in GeoMedia Professional and GeoMedia
Advantage](units_and_formats_tab_gmp.htm "Units and Formats Tab in GeoMedia Professional and GeoMedia Advantage"){#h130833
.jumptemplate target="_self"}, [Units and Formats Tab in GeoMedia
Essentials and GeoMedia
Viewer](units_and_formats_tab_gmv.htm "Units and Formats Tab in GeoMedia Essentials and GeoMedia Viewer"){#h130833
.jumptemplate target="_self"}) tab of the **GeoWorkspace Coordinate
System** dialog box.

**Delta**

Specifies the stream digitizing thinning tolerance for screen stream
digitizing and board stream digitizing. After geometry placement, the
tolerance reduces the number of streamed linear or area feature vertices
by filtering out redundant vertices. The delta tolerance determines
which points are significant and which are not used to represent a line.
Higher tolerance values result in the removal of more vertices. The
valid range of numeric values is greater than zero with no upper limit.

**Undo**

Select to turn **Undo** and **Redo** on. (This check box is selected by
default.)

**Limit undo operations**

Sets the buffer limit for the number of operations to be undoable or
redoable

**Number**

Sets the number of undoable or redoable operations. The default is 5.

**Default height value**

Specifies the value for the default height to be used when placing and
editing features.  The unit of measure is taken from the **Height** unit
on the **Units and Formats** tab of the **GeoWorkspace Coordinate
System** dialog box.

**Default direction type**

Specify that the default direction type be **Azimuth** or
**Bearing**.  The default setting is **Azimuth**.

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

- These options will not change between sessions.
- The **Properties** dialog box will open regardless of the **Display
  Properties dialog for new features** setting if the newly created
  features have required values that must be populated.
- When using existing geometry for digitizing, press TAB to reverse the
  direction of the highlight on a feature.
- Pressing and holding SHIFT temporarily overrides the current **Use
  existing geometry when digitizing** setting so that if it is on,
  pressing SHIFT will turn it off, and vice versa.
- The **Use existing geometry when digitizing** option is ignored when
  digitizing in an arc or angle placement mode.
