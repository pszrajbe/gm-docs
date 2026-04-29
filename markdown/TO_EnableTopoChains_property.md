# EnableTopoChains Property

### Description

The **EnableTopoChains** property determines whether the information
about a sequence of edges that represent each of the input feature
components is kept and the TopoChain capability is enabled.

### Syntax

object.**EnableTopoChains**

### Elements

**object**

Required. The **TopoFactory** object.

### DataType

Read-write Boolean

### Remarks

The default value is False for compatibility. If it is False, the
**TopoSystem::GetChain** and **TopoEdge::GetChain** methods and the
**TopoEdge::ChainCount** property return the error: \"No topo chain
information is available. To get the topo chain information, set
**TopoFactory::EnableTopoChains** before calling
**TopoFactory::Build**\".
