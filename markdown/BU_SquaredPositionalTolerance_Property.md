# SquaredPositionalTolerance Property

### Description

The **SquaredPositionalTolerance** property returns the square of the
current value for **PositionalTolerance** that is used to show how close
to zero a double precision floating point value must be before it is
considered to be equal to zero. Provided so that algorithms that would
otherwise require finding the square root of a value to compare to
**PositionalTolerance** can instead simply compare to the
**SquaredPositionalTolerance**.

### Syntax

object.**SquaredPositionalTolerance**

### Elements

**object**

Required. The **GeoMathService** object.

### DataType

Read-only DOUBLE

### Remarks

Category: PGeoMath.General

Uses positional tolerance: No; Required: Yes

Default value: PositionalTolerance \* PositionalTolerance

Influenced by **PositionalTolerance**
