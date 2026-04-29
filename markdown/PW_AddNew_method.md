# AddNew Method

### Description

The **AddNew** method can be called when a feature object is in the
Initialized or Uninitialized state. The **AddNew** method causes the
feature to enter the New state. This will bind the feature to a
temporary physical feature. At this point, the user can add data to the
feature object. This method will fail if the feature class does not have
keys.

### Syntax

object.**AddNew( )**

### Elements

**object**

Required. The **GFeature** interface.
