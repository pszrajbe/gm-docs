# BeginGeometry Method

### Description

The **BeginGeometry** method creates a new geometry (line, area, point)
object based upon the **PlacementType** property setting. This geometry
is set as the current geometry.

### Syntax

object.**BeginGeometry(*DGMGeometry, ConcatenationMode*)**

### Elements

**object**

Required. The **GeometryPlacementService** object.

**DGMGeometry**

***I/O***: Input ***R/O:*** Optional ***DataType:*** Variant\
***Description***: If a **DGMGeometry** is passed in, then it is set as
the current geometry.

**ConcatenationMode**

***I/O***: Input ***R/O:*** Optional ***DataType:*** Variant\
***Description:*** The concatenation parameter will determine how the
digitized geometry is added to the geometry passed in.

[![](list.gif){border="0" width="12"
height="11"}](DG_untitled00000130.htm) Select to display values for this
argument.

------------------------------------------------------------------------

**Note:** If the collection consists of a polygon containing other
polygons, then a special collection, *DGMBoundaryGeometry*, is returned.

------------------------------------------------------------------------

### Return Value

***DataType***: Long\
***Description***:

*Error_InvalidMap View* Failure to set a valid Map View

*Error_BeginEndViolation* Method called between Begin/End calls

*Error_InvalidProperties* Failure due to an invalid property

*Failure* Failure of some underlying service (such as **CreateObject**)

*Success* Success

*Error_InvalidGeometryParameter* The *DGMGeometry* passed in is invalid

*Error_InvalidConcatinationParameter* The *ConcatinationMode* is invalid

### Remarks

BeginGeometry and **EndGeometry** are complementary. Therefore, they
must be called in exactly that order. For example, calling
**BeginGeometry** twice and then **EndGeometry** on the same object is
not allowed.

Several of the **GeometryPlacementService** properties are
interdependent and must agree. These properties are checked during
**BeginGeometry**. For example, setting **PlacementType** to
*gmgpsCompositeAreal* and **PlacementMode** to *gmgpsPointByPoint* would
cause an error during **BeginGeometry**.

The **MapView** property must be set before **BeginGeometry** is called.
