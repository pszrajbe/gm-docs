# OutputSchemaTarget Property

### Description

The **OutputSchemaTarget** property is the output GML Schema definition.
This can be a file name, an ASP Response object, or a custom object that
supports persistence. Any custom COM object that supports
**QueryInterface** for **IStream**, **IPersistStream**, or
**IPersistStreamInit** can also be provided here.

If this property is not set, the **OutputDataTarget** property must be
set so that the GML data is exported alone.

### Syntax

object.**OutputSchemaTarget**

### Elements

**object**

Required. The **ExportToGMLService** object.

### DataType

Read-Write Variant

### Remarks

This is an optional property.
