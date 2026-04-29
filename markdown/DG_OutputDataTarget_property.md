# OutputDataTarget Property

### Description

The **OutputDataTarget** property is the output GML data. This can be a
file name, an ASP Response object, or a custom object that supports
persistence. Any custom COM object that supports **QueryInterface** for
**IStream**, **IPersistStream**, or **IPersistStreamInit** can also be
provided here.

If this property is not set, the **OutputSchemaTarget** property must be
set so that the GML schema definition is exported alone.

### Syntax

object.**OutputDataTarget**

### Elements

**object**

Required. The **ExportToGMLService** object.

### DataType

Read-Write Variant

### Remarks

This is an optional property.
