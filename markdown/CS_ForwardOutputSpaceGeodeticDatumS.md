# ForwardOutputSpaceGeodeticDatumStr Property

### Description

The **ForwardOutputSpaceGeodeticDatumStr** property sets the forward
output space horizontal geodetic datum used by the
**DatumTransformation** object by specifying a character string from a
list of standard (predefined) or named (configurable) geodetic datum
character string names. This property also returns the character string
for the currently assigned forward output space horizontal geodetic
datum.

When transforming in the forward direction this is the destination
(target) geodetic datum.

When using the **ForwardOutputSpaceGeodeticDatumStr** property to set
the forward output space geodetic datum, the string assigned to this
property must be an alpha-numeric character string that matches one of
those within the **GeodeticDatumStrings** collection.

### Syntax

object.**ForwardOutputSpaceGeodeticDatumStr**

### Elements

**object**

Required. The **DatumTransformation** object.

### DataType

Read-write String

### Remarks

Named horizontal geodetic datums are defined in the *NamedHDatum.ini*
configuration file.
