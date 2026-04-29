# TargetTitle Property

### Description

The **TargetTitle** property specifies the title of the new record to be
created in the Catalog.

### Syntax

object.**TargetTitle**

### Elements

**object**

Required. The **CreateCatalogRecordService** object.

### DataType

Read-Write String

### Remarks

This property is required.

The **Execute** method validates the uniqueness of the **TargetTitle**
in the Catalog. If a duplicate title is already present, an exception is
raised when **Execute** is called.
