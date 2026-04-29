##### SmartSnap Snaps in GeoMedia Professional and GeoMedia Advantage {#t131654 .heading5}

The command buttons in the **SmartSnap** group (GeoMedia Professional
and GeoMedia Advantage) allow you to turn vector and raster snaps on and
off as you work. Individual snaps can be turned on and off anytime a map
window is active, but the settings apply only when using placement
commands, such as **Insert Feature**, and editing commands, such as
**Edit Geometry** and **Continue Geometry**. With **SmartSnap** snaps
turned on, when you move the cursor to within a specified tolerance of a
locatable map object, a glyph is displayed on the cursor. The glyph that
displays depends on the location of the cursor relative to the selected
object. (The glyph is the same as the symbol on the corresponding
**SmartSnap** button. Clicking when the glyph is displayed places a
vertex at the snap point. The following list describes each of the
**SmartSnap** snaps.

### Vector Snaps {#vector-snaps .heading3}

- **Intersection Snap** toggles intersection snap on and off. This snap
  is off by default. The intersection snap glyph is displayed when the
  cursor is within the locate tolerance of the intersection point of two
  geometries.
- **End Point Snap** toggles end point snap on and off. This snap is on
  by default. The end point snap glyph is displayed when the cursor is
  within the locate tolerance of an end point of a line feature.
- **Vertex Snap** toggles vertex snap on and off. This snap is on by
  default. The vertex snap glyph is displayed when the cursor is within
  the locate tolerance of a vertex of a line or area feature.
- **On Element Snap** toggles on element snap on and off. This snap is
  on by default. The on element snap glyph is displayed when the cursor
  is within the locate tolerance of any point on a line or area feature.
- **Origin Snap** toggles origin snap on and off. This snap is on by
  default. The origin snap glyph is displayed when the cursor is within
  the locate tolerance of the origin point of a text object or a symbol.
- **Midpoint Snap** toggles midpoint snap on and off. This snap is on by
  default. The midpoint snap is displayed when the cursor is within the
  locate tolerance of the midpoint of a single segment in a line or area
  feature.
- **Tangent Snap** lets you create a snap point that is tangent to an
  existing arc segment. This snap is off by default.
- **Perpendicular Snap** lets you create a snap point that is
  perpendicular to an existing arc or line segment.  This snap is off by
  default.

### Raster Snaps {#raster-snaps .heading3}

- **Intersection Snap** toggles intersection snap on and off. This snap
  is off by default. The intersection snap glyph is displayed when the
  cursor is within the locate tolerance of the intersection point of two
  raster lines.
- **End of Line Snap** toggles end of line snap on and off. This snap is
  off by default. The end of line snap glyph is displayed when the
  cursor is within the locate tolerance of the end of a raster line.
- **Corner Snap** toggles corner snap on and off. This snap is off by
  default. The corner snap glyph is displayed when the cursor is within
  the locate tolerance of a corner. A corner is the point where a raster
  line changes direction abruptly at an angle close to 90 degrees. (The
  further from 90 degrees the angle is, the less likely corner snap will
  find it.)
- **Open Symbol Snap** toggles open symbol snap on and off. This snap is
  off by default. An open symbol refers to an unfilled circle. When you
  click within the open symbol snap tolerance, a point is placed in the
  center of the circle.
- **Closed Symbol Snap** toggles closed symbol snap on and off. This
  snap is off by default. A closed symbol refers to a filled circle.
  When you click within the closed symbol snap tolerance, a point is
  placed in the center of the circle.
- **Center Snap** toggles center snap on and off. This snap is off by
  default. The center snap glyph is displayed when the cursor is within
  the locate tolerance of the center of a raster line. A point is placed
  at the center of the raster line.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} In order to use raster snap, the
image has to be in binary format.

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [Setting SmartSnaps in GeoMedia Professional and GeoMedia             |
| Advantage](131652.htm){target="_self"}                                |
|                                                                       |
| [Setting SmartSnap Tolerances in GeoMedia Professional and GeoMedia   |
| Advantage](setting_smartsnap_tolerances.htm){target="_self"}          |
+-----------------------------------------------------------------------+
