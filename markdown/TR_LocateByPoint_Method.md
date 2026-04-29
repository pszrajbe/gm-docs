# LocationByPoint Method

### Description

The **LocationByPoint** method uses an input point, finds the nearest
location on each LRS feature that is within **SnapTolerance** of the
input point, and sets the values for the **OutputLRSKeys**,
**OutputMeasures**, **OutputMarkerNames**, and **OutputMarkerOffsets**
properties.

### Syntax

object.**LocationByPoint(*point*)**

### Elements

**object**

Required. The **LRSPrecisionLocationService** object.

**point**

***I/O***: Input ***R/O***: Required ***DataType***: Point\
***Description***:

### Remarks

Once all of the appropriate properties have been set, this method
triggers the **LRSPrecisionLocationService** to perform its calculations
and output the results. If an error occurs or the point is not located
on the LRS, an exception is raised.

The Coordinate System of the geometry specified in the
**LRSGeometryFieldName** property will be used for:

- All measurements that are performed by the service
- the Point geometry input to the **LocationByPoint** method
- **OutputPoints** property as a result of calling the
  **LocationByPoint** method.
