# Item Method

### Description

The **Item** method returns the **AddressElement** object according to
the specified index from the collection.

### Syntax

object.**Item(*index*)**

### Elements

**object**

Required. The **AddressElements** object.

**index**

***I/O***: Input ***R/O***: Required ***DataType***: Variant\
***Description***: Either a numeric value between 1 and the value of the
**Count** property, or a name of the particular **AddressElement**
object.

### Return Value

***DataType***: IAddressElement\
***Description***: The **AddressElement** object

### Remarks

An error is thrown if the index is out of range or if no
**AddressElement** with such a name exists in the collection.
