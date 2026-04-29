# DynamicPoint Method

### Description

The **DynamicPoint** method is used to generate a rubberbanding display
from the last point placed to the current cursor location. Dynamics are
drawn from the last **AddPoint** to the X, Y, Z point passed in. If the
**SnapService** is on and the point is snapped to an existing locatable
geometry, the modified point is used to draw dynamics. If
**CoincidentOn** is **True** and the current points are snapped to the
same geometry as the previously added point, then the portion of the
geometry between the previously added point and the snapped point is
displayed dynamically.

### Syntax

object.**DynamicPoint(*X, Y, Z, SnapType, CurrentlyCoincident,
MapView*)**

### Elements

**object**

Required. The **GeometryPlacementService** object.

**X**

***I/O***: Input/Output ***R/O:*** Required ***DataType:*** Double\
***Description***: The X component of the world coordinate of the point
to be dynamically displayed. If the point is snapped, the modified value
is returned.

**Y**

***I/O***: Input/Output ***R/O:*** Required ***DataType:*** Double\
***Description***: The Y component of the world coordinate of the point
to be dynamically displayed. If the point is snapped, the modified value
is returned.

**Z**

***I/O***: Input/Output ***R/O:*** Required ***DataType:*** Double\
***Description***: The Z component of the world coordinate of the point
to be dynamically displayed. If the point is snapped, the modified value
is returned.

**SnapType**

***I/O***: Output ***R/O:*** Required ***DataType:*** Long\
***Description***: If the **SnapService** is on, and the point is
snapped to an existing locatable geometry, the modified point is added
to the current geometry and returned. The **SnapType** returns either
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
***Description***: **CurrentlyCoincident** returns true if a coincident
copy was performed.

**MapView**

***I/O***: Input ***R/O:*** Required ***DataType:*** Variant\
***Description***: The MapView parameter is used to specify which
MapView the point came from. The MapView is needed to translate the
point if different coordinate systems are used in each MapView. If the
MapView is not sent, the coordinate system specified by the **MapView**
property is used.

### Return Value

***DataType***: Long ***Description:***

*Error_BeginEndViolation* 10002 - Method called outside Begin/End calls

*Failure* - Failure of some underlying service (such as
**CreateObject**)

*Success* - Success

1

### Remarks

This method can only be called between calls to **BeginGeometry** and
**EndGeometry**.

The number of points that can be used in the creation of a geometry is
limited by the type of that geometry and its placement method. For
example, it is invalid to call the **DynamicPoint** method when placing
an arc if three points have already been added to the geometry. The
**Complete** property can be used to determine if additional points are
valid.

This method is often used in response to a **MouseMove** event.

If **TemporaryPlacementMode** is **gmgpsGeometryByCoincidence**,
**DynamicPoint** returns without updating the dynamic display.

If **CoincidentOn** is **True**, the previous **AddPoint** is snapped to
a location on an existing geometry (or geometries), and the current
**DynamicPoint** snaps to a location on one of the previously snapped
geometries, then the portion of the geometry from the previous
**AddPoint** to the current **DynamicPoint** is displayed. Otherwise,
dynamics are drawn from the last **AddPoint** to the X, Y, Z point
passed in.

Notes on coincident copying :

- Discontiguous portions of a geometry cannot be copied.
- Snap is required in coincident placement.
- Coincidence can be turned on or off while a geometry is currently
  being digitized.
- You can only digitize coincident to geometries that are locatable.
- The portion of the polygon copied is from the last point to the
  current point via the shortest distance if **CoincidentDirection** is
  set to *gmgpsShortest*. Otherwise, this method copies the longest
  portion of the geometry extending from the last point to the current
  point.
- A straight line will be returned if the user tries to copy an
  unsupported geometry.

If **PlacementMode** = *gmgpsPolylineByAngle*, **DynamicPoint** behaves
differently.

Until a **BaseAngle** is determined, **DynamicPoint** acts normally.
Once a **BaseAngle** has been set, all points passed into
**DynamicPoint** are snapped to the line whose angle is that of
(BaseAngle + X\*IncrementAngle) before they are displayed in dynamics.

**Note**: Vector and Raster snap are not used in angular **** placement
mode. Therefore, coincidence cannot be used in *gmgpsPolylineByAngle*
placement mode (since coincidence requires snap).
