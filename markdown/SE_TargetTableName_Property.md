# TargetTableName Property

### Description

The **TargetTableName** property specifies the name of the target table
to create.

### Syntax

object.**TargetTableName**

### Elements

**object**

Required. The **AttachTableService** object.

### DataType

Read-Write String

### Remarks

When the **Execute** method is called, the table name is checked to be a
valid GDO table name (contain alphanumeric characters or underscores and
start with a character) and to be unique in the target database.
