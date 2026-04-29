# LRSGeometryFieldName Property

### Description

The **LRSGeometryFieldName** property gets or sets the name of a field
in the LRSrecordset that contains geometry for LRS features.

### Syntax

object.**LRSGeometryFieldName**

### Elements

**object**

Required. The **LRSPrecisionLocationService** object.

### DataType

Read/Write String

### Remarks

This property is required before the
**LocationByPoint/LocationByMeasure/LocationByMarkerOffset** methods can
be called. This field contains the linear geometry; the type should be
*gdbSpatial* and the subtype should be *gdbLinear*.

The Coordinate System of the geometry specified in the
**LRSGeometryFieldName** property will be used for:

- All measurements that are performed by the service.
- The Point geometry input to the **LocationByPoint** method.
- **OutputPoints** property as a result of calling any of the
  **LocationBy\...** methods.
