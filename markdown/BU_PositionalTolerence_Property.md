# PositionalTolerence Property

### Description

The **PositionalTolerence** property sets or gets the value for
**PositionalTolerance** that is used to show how close to zero a double
precision floating point value must be before it is considered to be
equal to zero. The value is used in many GeoMath functions when
comparing two values. If the difference in the values is less than the
**PositionalTolerance**, the values are considered to be equal.

### Syntax

object.**PositionalTolerence**

### Elements

**object**

Required. The **GeoMathService** object.

### DataType

Read-Write DOUBLE

### Remarks

Category: PGeoMath.General

Uses positional tolerance: No; The default value is .01 meter.

Influences the value of the **SquaredPositionalTolerance** property;
used by many methods (See the Remarks for individual methods for
details).
