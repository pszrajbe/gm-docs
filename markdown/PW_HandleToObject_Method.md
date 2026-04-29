# HandleToObject Method

### Description

The **HandleToObject** method provides a means for the user to convert a
handle, previously obtained by calling **ObjectToHandle**, to an object.
The purpose is to solve circular reference problems.

### Syntax

**HandleToObject(*lHandle*)**

### Elements

**lHandle**

***I/O***: Input ***R/O***: Required ***DataType***: Long\
***Description***:

### Return Value

***DataType***: Object\
***Description***:

### Remarks

In many environments, this could be considered dangerous, but in the
Feature Model, the Persistence Manager is holding onto a hard reference
to all objects, so as long as the Persistence Manager is running, all of
the objects in persistence will also be active in the system.
