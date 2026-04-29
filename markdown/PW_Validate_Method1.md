# Validate Method

### Description

The **Validate** method validates that the attribute is correct. There
is currently no validation done in the attribute, but it is provided for
future use. Validation can be either deep or shallow based on the first
parameter. If shallow, it will only validate itself and not its
subcomponents.

### Syntax

object.**Validate(*enumDeepOrShallow, vReasons*)**

### Elements

**object**

Required. The **GAttribute** interface.

**enumDeepOrShallow**

***I/O***: Input ***R/O***: Required ***DataType***:
[TraversalConstants](PW_TraversalConstants.htm)\
***Description***: Indicates whether or not to traverse the
subcomponents for validity.

**vReasons**

***I/O***: Output ***R/O***: Required ***DataType***: Variant\
***Description***: Returned reasons indicating invalidity.

### Return Value

***DataType***: Boolean\
***Description***: True if the attribute is valid

### Remarks
