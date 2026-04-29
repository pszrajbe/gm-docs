# ForwardInputSpaceGeodeticDatumStr Property

### Description

The **ForwardInputSpaceGeodeticDatumStr** property sets the forward
input space horizontal geodetic datum used by the
**DatumTransformation** object by specifying a character string from a
list of standard (predefined) or named (configurable) geodetic datum
character string names. This property also returns the character string
for the currently assigned forward input space horizontal geodetic
datum.

When transforming in the forward direction this is the source geodetic
datum.

When using the **ForwardInputSpaceGeodeticDatumStr** property to set the
forward input space geodetic datum, the string assigned to this property
must be an alpha-numeric character string that matches one of those
within the **GeodeticDatumStrings** collection.

### Syntax

object.**ForwardInputSpaceGeodeticDatumStr**

### Elements

**object**

Required. The **DatumTransformation** object.

### DataType

Read-write String

### Remarks

Named horizontal geodetic datums are defined in the *NamedHDatum.ini*
configuration file.
