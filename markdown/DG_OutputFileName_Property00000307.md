# OutputFileName Property

### Description

The **OutputFileName** property specifies the root name for the output
file to be created during the export process (includes the file path but
does not include the file extension). This is a required property.

Setting this property, along with the **OutputFileType** property, to an
existing AutoCAD DXF or DWG file will populate the values in the
**ExistingLayerNames** read-only property.

### Syntax

object.**OutputFileName**

### Elements

**object**

Required. The **ExportToAutoCADService** object.

### DataType

Read/Write String

### Remarks

The default value is NULL.
