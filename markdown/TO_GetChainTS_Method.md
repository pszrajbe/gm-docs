# GetChain Method

### Description

The **GetChain** method returns the **TopoChain** object associated with
a given index.

### Syntax

object.**GetChain(*index*)**

### Elements

**object**

Required. The **TopoSystem** object.

**index**

***I/O:*** Input ***R/O***: Required ***DataType***: long\
***Description***: Must be in the range from 1 to the value that is
returned by the **ChainCount** property.

### Return Value

***DataType***: **TopoChain**\
***Description:*** The returned **TopoChain** object.

### Remarks

An error is returned if topo chains were not enabled while building the
**TopoSystem** object. See the
[**TopoFactory::EnableTopoChains**](TO_EnableTopoChains_property.htm)
property for details.
