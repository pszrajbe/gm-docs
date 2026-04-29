# Validate Method

### Description

The **Validate** method validates the association role. This method
returns True if the association role is valid. Validation can be either
deep or shallow based on the first parameter. If shallow, it will only
validate itself and not its subcomponents.

### Syntax

object.**Validate(*enumDeepOrShallow, VReasons*)**

### Elements

**object**

Required. The **GAssociationRole** interface.

**enumDeeporShallow**

***I/O***: Input ***R/O***: Required ***DataType***:
[TraversalConstants](PW_TraversalConstants.htm)\
***Description***: Determines whether or not to traverse the
subcomponents for validity.

**VReasons**

***I/O***: Output ***R/O***: Required ***DataType***: Variant\
***Description***: Returned reason indicating invalidity.

### Return Value

***DataType***: Boolean\
***Description***: True if the association role is valid.

### Remarks
