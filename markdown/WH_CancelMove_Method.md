# CancelMove Method

### Description

The **CancelMove** method terminates an action that was initiated with
the **BeginMove** method. As a result, the geometry retains its original
position.

### Syntax

object.**CancelMove**

### Elements

**object**

Required. The **GeometryEditService** object.

### Remarks

Is the **CancelMove** method is called, the move action must be
restarted by using the **BeginMove** method. Calling either the **Move**
method or the **EndMove** method after calling the **CancelMove** method
results in an error.
