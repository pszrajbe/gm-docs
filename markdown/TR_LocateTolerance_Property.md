# SnapTolerance Property

### Description

The **SnapTolerance** property gets or sets the tolerance value that is
used to locate one or more LRS Feature geometries.

### Syntax

object.**SnapTolerance**

### Elements

**object**

Required. The **LRSPrecisionLocationService** object.

### DataType

Read/Write Double

### Remarks

This property is required before the **LocationByPoint** method can be
called. The **LRSMeasureUnit** property is used to determine the unit of
this value. The Coordinate System of the geometry specified in the
**LRSGeometryFieldName** property will be used for:

- All measurements that are performed by the service.
- The Point geometry input to the **LocationByPoint** method.
- **OutputPoints** property as a result of calling any of the
  **LocationBy\...** methods.
