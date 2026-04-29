# ForwardInputSpaceVerticalDatumStr Property

### Description

The **ForwardInputSpaceVerticalDatumStr** property sets the forward
input space vertical datum used by the **DatumTransformation** object by
specifying a character string from a list of standard (predefined)
vertical datum character string names. This property also returns the
character string for the currently assigned forward input space vertical
datum.

When transforming in the forward direction this is the source vertical
datum.

When using the **ForwardInputSpaceVerticalDatumStr** property to set the
forward input space vertical datum, the string assigned to this property
must be an alpha-numeric character string that matches one of those
within the **VerticalDatumStrings** collection.

### Syntax

object.**ForwardInputSpaceVerticalDatumStr**

### Elements

**object**

Required. The **DatumTransformation** object.

### DataType

Read-write String

### Remarks
