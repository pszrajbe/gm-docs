# IsEquivalent Method

### Description

The **IsEquivalent** method compares the object with another
**AddressDefinition** object.

### Syntax

object.**IsEquivalent(*\*rhs*)**

### Elements

**object**

Required. The **AddressDefinition** object.

**\*rhs**

***I/O***: Input ***R/O***: Required ***DataType***: IAddressDefinition\
***Description***: The second **AddressDefinition** object with which to
compare.

### Return Value

***DataType***: Boolean\
***Description***: On output, contains the result of the comparison.

### Remarks

The following conditions must be met for the objects to be *equivalent*
(that is, for method to return True):

- The **Count** properties must be equal.
- The order must be the same.
- The **IsRequired** properties must be identical.
- The **Name** properties must be equal.

Note that descriptions and suggested field names are disregarded.
