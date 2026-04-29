# GetFunctionDefinition Method

### Description

The **GetFunctionDefinition** method returns the description of the
given function.

### Syntax

object.**GetFunctionDefinition(*ActiveFunctionIndex*)**

### Elements

**object**

Required. The **IGMCustomFunctionPackage** interface.

**ActiveFunctionIndex**

***I/O***: Input ***R/O***: Required ***DataType***: Long\
***Description***: The function for which the description is returned.

### Return Value

***DataType***: Variant\
***Description***: Returns a one-dimensional array of strings with 5
items in it. See the Remarks.

### Remarks

The following is the description of the items in the array that is
returned, with an example for the function ABS:

![](GetFunctionDefinition.gif){vspace="0" hspace="0" border="0"}
