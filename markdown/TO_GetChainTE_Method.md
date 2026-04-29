# GetChain Method

### Description

The **GetChain** method returns the **TopoChain** object associated with
this edge, given its index on this edge.

### Syntax

object.**GetChain(*index*)**

### Elements

**object**

Required. The **TopoEdge** object.

**index**

***I/O:*** Input ***R/O***: Required ***DataType***: long\
***Description***: A sequential chain index for the edge, falling
between 1 and **TopoEdge.ChainCount**.

### Return Value

***DataType***: **TopoChain**\
***Description:*** The returned **TopoChain** object.

### Remarks

The returned **TopoChain** object is set up so that calling **NextEdge**
on it returns the edge (or the reversed edge).
