# Transactions Property

### Description

The **Transactions** property indicates whether transactions are
supported. If this property is **True**, a series of changes made to the
database is recorded. Recording allows changes to be rolled back
(undone) or committed (saved).

If the **Transactions** property is **False**, changes made to the
database are not recorded.

### Syntax

object.**Transactions**

### Elements

**object**

Required. The **Connection** object.

### DataType

Read-only Boolean.

### Remarks

This property is only available when the connection is open.
