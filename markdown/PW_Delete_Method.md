# Delete Method

### Description

The **Delete** method can be called when a feature is in the Initialized
state. The **Delete** method causes the feature to enter the
Uninitialized state. In this state, the feature object exists in memory
but does not represent any real world object. When a feature is deleted,
it also disassociates itself from other objects. This method will fail
if the feature class does not have keys.

### Syntax

object.**Delete( )**

### Elements

**object**

Required. The **GFeature** interface.
