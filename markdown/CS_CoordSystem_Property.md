# CoordSystem Property

### Description

The **CoordSystem** property returns the **CoordSystem** object which is
directly contained within the **CoordSystemsMgr** object. This
coordinate system is the central coordinate system to which all of the
alternate coordinate system paths within the coordinate systems manager
connect, thus allowing point transformations from the central coordinate
system's reference spaces to alternate reference spaces (and vice
versa).

### Syntax

object.**CoordSystem**

### Elements

**object**

Required. The **CoordSystemsMgr** object.

### DataType

Read-only reference to an otherwise editable **CoordSystem** object

### Remarks

It is not possible to change the **CoordSystemsMgr.CoordSystem** via a
direct set, since the property is read-only. To accomplish this, use the
**CopyTo** method on the new **CoordSystem** and specify the
**CoordSystemsMgr.CoordSystem** as the destination argument.
