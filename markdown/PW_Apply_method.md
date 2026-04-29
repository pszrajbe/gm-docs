# Apply Method

### Description

The **Apply** method is used to store the changes that occurred in the
control to the object(s).

### Syntax

object.**Apply( )**

### Elements

**object**

Required. The **GDefinitionControl** interface.

### Remarks

The changes are made to the **GPersistData** of the component, but they
are not committed to the database until a **CommitChanges** is done on
the **GPersistManager**.
