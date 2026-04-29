# Close Method

### Description

The **Close** method closes the database connection or closes the
current recordset.

For the **GDatabase** object, the **Close** method closes the currently
opened GDatabase object but does not delete the database from the disk.
This method automatically closes any open **GRecordset** objects in the
database.

### Syntax

object.**Close**

### Elements

**object**

Required. The **GDatabase** or **GRecordset** object.

### Remarks

Use the **Update** method before using the **Close** method to include
changes and additions made to the database. Otherwise, all unsaved
changes are lost and pending transactions revert to their last saved
values.

Performing an operation on the **GDatabase** or on any object under it
after calling the **GDatabase**.**Close** method, returns an error (and
adds it to the **GErrors** collection). The exceptions are accessing the
**GErrors** collection and calling the **GetExtension** or
**OpenDatabase** methods.
