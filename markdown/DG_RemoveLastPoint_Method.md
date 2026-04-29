# RemoveLastPoint Method

### Description

The **RemoveLastPoint** method removes the last point added to the
current segment of the geometry being digitized.

### Syntax

object.**RemoveLastPoint**

### Elements

**object**

Required. The **GeometryPlacementService** object.

### Return Value

***DataType***: Long\
***Description:***

*Error_BeginEndViolation* Method called outside Begin/End calls

*Failure* Failure of some underlying service (such as **CreateObject**)

*Success* Success

*Error_NoPoints*

### Remarks

If the current geometry is a *compositeGeometry*, then this method does
not remove points past the beginning of the current element of the
composite. For example, if a *compositeLinear* geometry has been
digitized that contains an arc followed by a polyline with three points,
then no more than three calls to remove the last point are valid.
Similarly, if a portion of a geometry was digitized as coincident, then
the **RemoveLastPoint** method does not "back up" into the copied
portion.

If **TemporaryPlacementMode** is **gmgpsGeometryByCoincidence**,
**RemoveLastPoint** returns an error.

The **RemoveLastPoint** method can only be called between calls to
**BeginGeometry** and **EndGeometry**.
