# ID Property

### Description

The **ID** property returns the index of the **TopoChain** that can be
used to access it through the **GetChain** method of the **TopoSystem**
object.

### Syntax

object.**ID**

### Elements

**object**

Required. The **TopoChain** object.

### DataType

Read-only Long

### Remarks

It is a sequential 1-based index. Its value can be from 1 to
**TopoSystem.ChainCount**.
