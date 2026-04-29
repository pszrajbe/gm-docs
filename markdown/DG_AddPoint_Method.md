# AddPoint Method

### Description

The **AddPoint** method adds a point to the current geometry.

### Syntax

object.**AddPoint(*X, Y, Z, SnapType, CurrentlyCoincident, Map View*)**

### Elements

**object**

Required. The **GeometryPlacementService** object.

**X**

***I/O***: Input/Output ***R/O:*** Required ***DataType:*** Double\
***Description:*** The X component of the world coordinate of the point
to be added. If the point is snapped, the modified value is returned.

**Y**

***I/O***: Input/Output ***R/O:*** Required ***DataType:*** Double\
***Description:*** The Y component of the world coordinate of the point
to be added. If the point is snapped, the modified value is returned.

**Z**

***I/O***: Input/Output ***R/O:*** Required ***DataType:*** Double\
***Description:*** The Z component of the world coordinate of the point
to be added. If the point is snapped, the modified value is returned.

**SnapType**

***I/O***: Output ***R/O:*** Required ***DataType:*** Long\
***Description:*** If the **SnapService** is on and the point is snapped
to an existing locatable geometry, the modified point is added to the
current geometry and returned. The ***SnapType*** will return either
*gmssNotSnapped* or the type of snap performed (*gmssCorner*,
*gmssEndOfLine*, *gmssVertex*, and so forth).

[![](list.gif){border="0" width="12"
height="11"}](DG_untitled00000034.htm) Select to display values for the
**SnapTypeConstants**.

[![](list.gif){border="0" width="12"
height="11"}](DG_untitled00000031.htm) Select to display values for the
**RasterSnapTypeConstants**.

**CurrentlyCoincident**

***I/O***: Output ***R/O:*** Required ***DataType:*** Boolean\
***Description:*** *CurrentlyCoincident* returns **True** if a
coincident copy was performed.

**Map View**

***I/O***: Input ***R/O:*** Required ***DataType:*** Variant\
***Description:*** Specifies the Map View from which the point
originates. The Map View is needed to translate the point if different
coordinate systems are used in each Map View.

### Return Value

***DataType***: Long\
***Description:***

Error_BeginEndViolation - Method called outside Begin/End calls

*Failure* - Failure of some underlying service (such as
**CreateObject**)

*Success* - Success

*Error_InvalidGeometry* - The added point would invalidate the geometry

### Remarks

The method can only be called between calls to **BeginGeometry** and
**EndGeometry**.

At least one **AddPoint** call must be made before **EndGeometry**
returns a valid geometry.

Other geometries restrict the valid number of **AddPoint** calls
further. For example, an arc requires exactly three calls to the
**AddPoint** method, while polygons require a minimum of three calls.
Note that the **Complete** and **Valid** properties returning
information as to whether more points are allowed or required.

If **CoincidentOn** is **True** and **TemporaryPlacementMode** is not
**gmgpsGeometryByCoincidence**, the previous **AddPoint** snapped to a
location on an existing geometry (or geometries), and the current
**AddPoint** snaps to a location on one of the previously snapped
geometries, then the portion of the geometry from the previous
**AddPoint** to the current **AddPoint** is copied to the geometry being
placed. Otherwise, only the current **AddPoint** is added to the
geometry. The current **AddPoint** is then used to determine a new
coincident geometry set.

Notes on coincident copying:

- Discontiguous portions of a geometry cannot be copied.
- Snap is required in coincident placement.
- Coincidence can be turned on or off while a geometry is currently
  being digitized.
- You can only digitize coincident to geometries that are locatable.
- The portion of the polygon copied is from the last point to the
  current point via the shortest distance if **CoincidentDirection** is
  set to *gmgpsShortest*. Otherwise the longest portion of the geometry
  from the last point to the current point is copied.
- A straight line will be returned if the user tries to copy an
  unsupported geometry.

If **PlacementMode** = *gmgpsPolylineByAngle*, **AddPoint** behaves
differently.

The first point added to a new geometry acts normally. The next point
will be used to define a base angle. Once a **BaseAngle** is
established, all further points snap to the line whose angle is that of
(BaseAngle + X\*IncrementAngle) where X is an integer. For example, this
could be used to restrict all placement to 90 degrees while placing
buildings.

**Note**: Snap does not work with **PlacementMode** *=
gmgpsPolylineByAngle*.

If **TemporaryPlacementMode** is **gmgpsGeometryByCoincidence**,
**AddPoint** behaves as follows:

- The previous point passed to **AddPoint** defines the point on
  coincident geometry to use as the starting point.
- After setting **TemporaryPlacementMode** to
  **gmgpsGeometryByCoincidence**, the next point passed to **AddPoint**
  defines the end point from the coincident geometry. The service adds
  the points to the element being constructed.
- The next **AddPoint** call ends the temporary placement mode, and sets
  it to **gmgpsDefaultPlacement**.
