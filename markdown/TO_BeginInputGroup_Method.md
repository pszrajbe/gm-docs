# BeginInputGroup Method

### Description

The **BeginInputGroup** method along with **EndInputGroup** are used to
delimit the input features of a group.

### Syntax

object.**BeginInputGroup()**

### Elements

**object**

Required. The **TopoFactory** object.

### Return Value

***DataType***: long\
***Description:*** This method returns the identifier of the started
group. The first group has the identifier 1, the second group has the
identifier 2, etc.

### Remarks

This method throws an error if there is another group already "in
progress" (i.e., if **BeginInputGroup** has been previously called
without a corresponding **EndInputGroup**).
