# Geometry Property

### Description

The **Geometry** property specifies the geometry object to measure.

### Syntax

object.**Geometry**

### Elements

**object**

Required. The **MeasurementService** object.

### DataType

Read-write geometry object

### Remarks

This property is required to be set prior to obtaining a measurement via
any of the output measurement properties or calling the
**PointFromDistanceAndAzimuth** method. If it has not been set before
such calls an error will be returned. There is no default. The object
may be any of the valid GeoMedia geometry objects when obtaining a
measurement via any of the output measurement properties. When intending
to call the **PointFromDistanceAndAzimuth** method the geometry should
be a **Point** geometry.

A geometry object can be retrieved through a recordset. The record for
which geometry is retrieved must have a geometry field of type
*gdbspatial*.
