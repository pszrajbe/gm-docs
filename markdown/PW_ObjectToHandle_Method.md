# ObjectToHandle Method

### Description

The **ObjectToHandle** method is the means that allows the user to get a
handle (reference) to an object without having to actually hold onto the
object. This permits the user to hold onto objects in the feature model
without creating circular references.

### Syntax

**ObjectToHandle(*pdispObject*)**

### Elements

**pdispObject**

***I/O***: Input ***R/O***: Required ***DataType***: Object\
***Description***:

### Return Value

***DataType***: Long\
***Description***:

### Remarks

In many environments, this could be considered dangerous, but in the
Feature Model, the Persistence Manager is holding onto a hard reference
to all objects, so as long as the Persistence Manager is running, all of
the objects in persistence will also be active in the system.
