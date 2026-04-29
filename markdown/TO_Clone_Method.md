# Clone Method

### Description

The **Clone** method returns the duplicate of the **TopoSystem** object.

### Syntax

object.**Clone( )**

### Elements

**object**

Required. The **TopoSystem** object.

### Return Value

***DataType***: **TopoSystem**\*\*\
***Description:***

### Remarks

The operation does lazy copying: the original object and its duplicate
share the same data until a method such as **Simplify** or **Smooth**
that modifies the geometry is called. This method can be called several
times.
