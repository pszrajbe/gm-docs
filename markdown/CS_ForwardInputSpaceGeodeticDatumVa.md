# ForwardInputSpaceGeodeticDatumVal Property

### Description

The **ForwardInputSpaceGeodeticDatumVal** property sets the forward
input space horizontal geodetic datum used by the
**DatumTransformation** object by assigning a predefined horizontal
geodetic datum constant to the property. This property also returns the
constant value for the currently assigned forward input space horizontal
geodetic datum.

When transforming in the forward direction this is the source geodetic
datum.

Select the **Constant** button for a list of constant values and names.

### Syntax

object.**ForwardInputSpaceGeodeticDatumVal**

### Elements

**object**

Required. The **DatumTransformation** object.

### DataType

Read-write Long

### Remarks

This property cannot be used to specify a named datum from the
*NamedHDatum.ini* configuration file. The
**ForwardInputSpaceGeodeticDatumStr** property must be used to specify a
named datum. When the **ForwardInputSpaceGeodeticDatumStr** property is
used to specify a named datum this property will return the value
*csgdNamed*, which by itself is an ambiguous definition of the forward
input space horizontal geodetic datum. When the value *csgdNamed* is
obtained the caller must then reference the
**ForwardInputSpaceGeodeticDatumStr** property to obtain a non-ambiguous
definition of the forward input space geodetic datum.
