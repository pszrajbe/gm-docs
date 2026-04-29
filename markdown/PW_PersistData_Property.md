# PersistData Property

### Description

The **PersistData** property is initially set by the persist manager
object. The output **GPersistData** object contains the persistent
information of a metadata object. The **GPersist** object can update the
properties in the **GPersistData** object to reflect changes in its
metadata. In addition, users of the persistable objects can also update
properties in the **GPersistData** object.

### Syntax

object.**PersistData**

### Elements

**object**

Required. The **GPersist** interface.

### DataType

Read/Write **GPersistData**

### Remarks

Upon setting this property, the implementer of this property should
validate that the contents in the **GPersistData** match the contents of
the object it is setting it on. If the **PersistData** property is
reinitialized, the object receiving this should take this as a sign to
clean up all internal structures and to release any objects that are
being held onto.
