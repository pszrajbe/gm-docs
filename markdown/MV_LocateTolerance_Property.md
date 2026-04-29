# LocateTolerance Property

### Description

The **LocateTolerance** property controls the size of the locate circle
on the mouse pointer. The valid tolerance is between 3 and 12. The
default value of value is 3.

### Syntax

object.**LocateTolerance**

### Elements

**object**

Required. The **GMMapView** object.

### DataType

Read-Write long

### Remarks

If the **LocateTolerance** property is set to less than 3, the value
defaults to 3. If the **LocateTolerance** property is set to greater
than 12, the value defaults to 12.
