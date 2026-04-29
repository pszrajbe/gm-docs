# Append Property

[Example](https://sgisupport.intergraph.com/infocenter/index?page=content&id=CE2330)

### Description

The **Append** property specifies whether to replace the contents or to
append to the contents of the existing output file.

When appending data to an existing output file, the feature class
definition of the input feature class recordset must match that of the
existing output file geodatabase table.

### Syntax

object.**Append**

### Elements

**object**

Required. The **ExportToFGDBService** object.

### DataType

Read-Write Boolean

### Remarks

The default value is False.
