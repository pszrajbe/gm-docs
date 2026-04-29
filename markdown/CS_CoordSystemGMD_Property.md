# CoordSystem Property

### Description

The **CoordSystem** property specifies the **CoordSystem** object which
is defined or reviewed using the control.

### Syntax

object.**CoordSystem**

### Elements

**object**

Required. The **GMDefCoordSystemControl** object.

### DataType

Read/Write Object

### Remarks

This property is required to be set prior to calling the **Show**
method. If it has not been set, and **Show** is called, it returns an
error. There is no default. If the user exits the dialog box by clicking
OK, the **CoordSystem** is updated.
