# ClearAll Method

### Description

The **ClearAll** method prepares the **TopoFactory** object for
secondary usage.

### Syntax

object.**ClearAll()**

### Elements

**object**

Required. The **TopoFactory** object.

### Remarks

The **ClearAll** method must be called after the **Build** method is
called, if the **TopoFactory** object is to be used in the generation of
any further **TopoSystem** objects.
