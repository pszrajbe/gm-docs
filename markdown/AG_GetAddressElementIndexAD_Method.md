# GetAddressElementIndex Method

### Description

The **GetAddressElementIndex** method returns the numeric index of the
specified address element.

### Syntax

object.**GetAddressElementIndex(*name*)**

### Elements

**object**

Required. The **AddressDefinition** object.

**name**

***I/O***: Input ***R/O***: Required ***DataType***: String\
***Description***: The address element name.

### Return Value

***DataType***: Long\
***Description***: The returned index, which is a (1-based ordinal)
number of the address element.

### Remarks

An error is thrown if the method fails to find the element with the
specified name.
