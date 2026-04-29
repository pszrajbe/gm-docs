# LinkFieldName Property

### Description

The **LinkFieldName** property specifies the name of the **GField** from
the input recordset that is used as the link field.

### Syntax

object.**LinkFieldName**

### Elements

**object**

Required. The **ExportToAutoCADService** object.

### DataType

Variant (VT_BSTR)

### Remarks

The specified field\'s value is used to write the linkage information
for the corresponding record. This is required if the
**AttributeExportMode** is set to *gmExACADAttributesAsDatabaseLinks*.
The specified value is ignored if the **LinkPathName** refers to an
existing link path of the output drawing file (in append mode).

The default value is VT_NULL.

The data type of the specified **GField** must be one of the following:

- gdbInteger
- gdbLong
- gdbDouble
- gdbByte
- gdbBoolean
- gdbSingle
- gdbCurrency
