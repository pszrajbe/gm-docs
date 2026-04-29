# ForwardOutputSpaceVerticalDatumStr Property

### Description

The **ForwardOutputSpaceVerticalDatumStr** property sets the forward
output space vertical datum used by the **DatumTransformation** object
by specifying a character string from a list of standard (predefined)
vertical datum character string names. This property also returns the
character string for the currently assigned forward output space
vertical datum.

When transforming in the forward direction this is the destination
(target) vertical datum.

When using the **ForwardOutputSpaceVerticalDatumStr** property to set
the forward output space vertical datum, the string assigned to this
property must be an alpha-numeric character string that matches one of
those within the **VerticalDatumStrings** collection.

### Syntax

object.**ForwardOutputSpaceVerticalDatumStr**

### Elements

**object**

Required. The **DatumTransformation** object.

### DataType

Read-write String

### Remarks
