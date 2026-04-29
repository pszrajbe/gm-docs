# CoordSystem Property

### Description

The **CoordSystem** property specifies the coordinate system of the
geometry that is measured.

### Syntax

object.**CoordSystem**

### Elements

**object**

Required. The **MeasurementService** object.

### DataType

Read-write **CoordSystem** object

### Remarks

This coordinate system is used to transform the geometry as needed to
the required reference space.

This property is required to be set prior to obtaining a measurement via
any of the output measurement properties or calling the
**PointFromDistanceAndAzimuth** method. If it has not been set before
such calls an error will be returned. There is no default. If the
**CoordSystem** property is set to a projection type coordinate system
having an undefined projection algorithm the **ReferenceSpace** property
will be set to the value *gmcssProjection*.
