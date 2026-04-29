# EndInputGroup Method

### Description

The **EndInputGroup** method marks the end of the current group of input
features.

### Syntax

object.**EndInputGroup()**

### Elements

**object**

Required. The **TopoFactory** object.

### Remarks

This method throws an error if there is not a group already "in
progress" (i.e., if **BeginInputGroup** has not been previously called).
