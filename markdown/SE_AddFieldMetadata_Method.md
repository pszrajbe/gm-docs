# AddFieldMetadata Method

### Description

The **AddFieldMetadata** method adds field metadata according to the
values set in the specified **FieldProperty** object.

### Syntax

object.**AddFieldMetadata(*Properties*)**

### Elements

**object**

Required. The **MetaDataService** object.

**Properties**

***I/O***: Input/Output ***R/O:*** Required ***DataType:*** Object\
***Description:*** The **FieldProperty** object used to place new field
metadata in the database.

### Remarks

This method returns an error if metadata for the specified field already
exists.
