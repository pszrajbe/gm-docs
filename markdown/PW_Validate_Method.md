# Validate Method

### Description

The **Validate** method validates the state of the persist object. The
method can perform a deep traversal to validate itself and all the
objects that it holds onto, or it can do a shallow traversal to validate
its contents only. The validation is a metadata validation, and not a
data validation.

### Syntax

object.**Validate(*shTraversalMethod, pvErrors*)**

### Elements

**object**

Required. The **GPersist** interface.

**shTraversalMethod**

***I/O***: Input ***R/O***: Required ***DataType***:
[TraversalConstants](PW_TraversalConstants.htm)\
***Description***:

**pvErrors**

***I/O***: Input/Output ***R/O***: Required ***DataType***: Variant\
***Description***:

### Return Value

***DataType***: Boolean\
***Description***:

### Remarks
