# AddNew Method

### Description

The **AddNew** method creates a new record for a dynaset-type
**GRecordset** object. This method creates a new record; however, the
record is not part of the **GRecordset** object until the record set is
updated.

### Syntax

object.**AddNew**

### Elements

**object**

Required. A dynaset-type **GRecordset** object.

### Remarks

The record created by the **AddNew** method contains field values that
are the default values (if specified) or null. After creating the
record, use the **GRecordSet** and **GField** objects\' methods and
properties to specify the desired data and parameters.

**Note:** After adding the record and specifying the record\'s data, use
[**Update**](GD_Update_Method.htm) method to write the changes and to
add the record to the record set.
