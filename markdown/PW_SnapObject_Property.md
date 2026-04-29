# SnapObject Property

### Description

The **SnapObject** property specifies the object which was snapped to.
This object could come in many forms, for example: (generically)
Geometry, LocatedObject, or even a user-defined object.

### Syntax

object.**SnapObject**

### Elements

**object**

Required. The **SnapResult** object.

### DataType

Read-Write Object

### Remarks

For the standard Snap Operation to work with the **SnapObject**, this
object cannot be a user-defined object. If it is a user-defined object,
the Snap Operation will expect its parent object or a custom object to
handle the snap functionality.
