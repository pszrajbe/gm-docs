# OverwriteExistingFile Property

### Description

The **OverwriteExistingFile** specifies whether or not the XML file
should be overwritten if it already exists.

### Syntax

object.**OverwriteExistingFile**

### Elements

**object**

Required. The **AFMExportService** object.

### DataType

Read-Write Boolean

### Remarks

This property is optional. The default value is False. An error is
raised if the value is False and the file already exists.
