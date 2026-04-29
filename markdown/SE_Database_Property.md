# Database Property

### Description

The **Database** property specifies the database to be used by this
service for obtaining table, field, and index information.

### Syntax

object.**Database**

### Elements

**object**

Required. The **MetaDataService** object.

### DataType

Read-only Object

### Remarks

Before table and field metadata can be processed, you must have defined
all necessary tables, fields, and indexes in the actual database
warehouse returned from **MetadataService.Database** property. It is
recommended that you do not use the **Connection.Database** property
directly when defining this information.
