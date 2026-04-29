# ActiveFunctionIndex Property

### Description

The **ActiveFunctionIndex** property gets or sets the active function
ID.

### Syntax

object.**ActiveFunctionIndex**

### Elements

**object**

Required. The **IGMCustomFunctionPackage** interface.

### DataType

Read-Write Long

### Remarks

The purpose of this property is to activate the function in the package.
Almost all properties depend on the value of this property because
evaluation and validation is done only on the active function.

The function ID is a value from 0 to Count-1. By default, it is set to
zero.
