# OutputPoints Property

### Description

The **OutputPoints** property gets a Points collection which is the
result of calling one of the **LocationBy\...** methods.

### Syntax

object.**OutputPoints**

### Elements

**object**

Required. The **LRSPrecisionLocationService** object.

### DataType

Read-Only Variant

### Remarks

Populated by the service when any of the **LocationBy** methods are
called. Multiple output points are possible for the **LocationByPoint**
method if multiple LRS features are within **SnapTolerance**. The
resulting points will be the closest point on each route. Only a single
PointGeometry will be in the collection as a result of calling the
**LocationByMeasure** and **LocationByMarkerOffset** methods.

The Coordinate System of the geometry specified in the
**LRSGeometryFieldName** property will be used for:

- all measurements that are performed by the service
- the Point geometry input to the **LocationByPoint** method
- **OutputPoints** property as a result of calling any of the
  **LocationBy\...** methods
