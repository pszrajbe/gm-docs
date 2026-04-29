# SetValue Method

### Description

The **SetValue** method stores a value for a named property. If the
property does not exist, it is created. The contents of the value can be
anything that is persistable by the persist manager.

### Syntax

object.**SetValue(*sName, vValue*)**

### Elements

**object**

Required. The **GPersistData** interface.

**sName**

***I/O***: Input ***R/O***: Required ***DataType***: String\
***Description***:

**vValue**

***I/O***: Input ***R/O***: Required ***DataType***: Variant\
***Description***:

### Remarks

If the property is updated with a value of VT_EMPTY, the property is
assumed to no longer be in use and is removed from persistence and from
the persist object after the next save. The property name cannot be
\'Parent,\' which is a reserved word for persistence. The version number
must be a version of this object that is registered. It is assumed, but
is not a requirement, that this version will be set to the most current
version when it is saved.

Each property in an object is read/write. An array item can be added to
or removed from an array. To let the persist system know about the
changes to an array, the user must set the property in the persist data
object to update the array. To let the object holding the bag of
persistable properties know that its persistable properties have
changed, the user must reset the **PersistData** property of the
**GPersist** interface on the persistent object. Persistable properties
are retrieved and set through the **GPersistData** object.

Note that arrays of objects are not required. If it is not set, an empty
collection is created.
