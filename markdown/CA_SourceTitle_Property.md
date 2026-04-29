# SourceTitle Property

### Description

The **SourceTitle** property specifies the title of the record from
which the information is to be copied into the new record.

### Syntax

object.**SourceTitle**

### Elements

**object**

Required. The **CreateCatalogRecordService** object.

### DataType

Read-Write String

### Remarks

This property is Optional.

The **Execute** method validates the presence of a record with the
**SourceTitle** in the Catalog. If it is not present, an exception is
raised. If this property is not set, the **Execute** method creates a
record with only the title field populated.
