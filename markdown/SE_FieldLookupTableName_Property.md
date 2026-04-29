# FieldLookupTableName Property

### Description

The **FieldLookupTableName** property returns the name of the metadata
table containing the field look-up information for the application.

### Syntax

object.**FieldLookupTableName**

### Elements

**object**

Required. The **MetaDataService** object.

### DataType

Read-only String

### Remarks

The field lookup table **IndexID** field contains a unique identifier
for each field. The identifier can be used to reference the information
in the metadata tables for any field listed in the field lookup table.
