# Move Method

### Description

The **Move** method reorders the field definition.

### Syntax

object.**Move *(bstrInputName, vBeforeIndex, vAfterIndex)***

### Elements

**object**

Required. The **FieldDefinitions** object.

**bstrInputName**

***I/O***: Input ***R/O***: Required ***DataType***: String\
***Description***:

**vBeforeIndex**

***I/O***: Input ***R/O***: Optional ***DataType***: Variant\
***Description:***

**vAfterIndex**

***I/O***: Input ***R/O***: Optional ***DataType***: Variant\
***Description:***

### Return Value

***DataType***:\
***Description:***

### Remarks

This method moves specified field definition within the collection
before a specified field or after a specified field. If the name does
not exist, an exception is thrown.
