## Construct Circular Fillet Dockable Control {#t131645 .heading2}

Open this dockable control by selecting **Vector \> Geometry \> Edit \>
Construct Circular Fillet** (GeoMedia Professional).  This dockable
control lets you set the feature class for the circular fillet and
determine how it will be placed.

### Options {#options .heading3}

**Select feature class**

Select a linear feature class for the fillet to be constructed.

**Radius**

When disabled, this text box dynamically displays the radius of the
fillet being constructed as you move the cursor.  When the text box is
enabled (when the **Lock** check box is checked), you can enter the
radius of the fillet being constructed.

**Lock**

Select to enable the **Radius** text box so that you may enter a radius
value that will be used to construct the fillet.  The radius value is
locked in, so that as the cursor is moved, the fillet remains at the
constant radius value specified in the **Radius** text box, regardless
of the position of the cursor. (When the **Lock** check box is not
selected and the cursor is moved, the radius of the fillet changes to
construct the fillet dynamically.)

**Trim excess**

Select to trim the excess of both selected segments at their point of
tangency with the fillet.  If the selected segments belong to the same
feature instance, the fillet will be merged with the selected trimmed
segments into the same feature instance.  If the segments belong to
different feature instances in the same feature class or in different
feature classes, the fillet will be inserted as a new standalone feature
into the feature class selected through this dockable control; or it
will be inserted into the feature class that contains the first selected
segment if this feature class is linear and no feature class has been
selected through the dockable control.
