# FieldDefinitions Property

### Description

The **FieldDefinitions** property sets or gets the collection of field
definitions that override the input field metadata definitions.

### Syntax

object.**FieldDefinitions**

### Elements

**object**

Required. The **SchemaProjectionPipe** object.

### DataType

Read-only FieldDefinitions object

### Remarks

Although the property itself is read-only, the collection object is
read/write. It is by default empty (zero items in the collection). If
included in the output recordset, each field definition added to the
collection will manifest itself as an output field in the
OutputRecordset. The order of the fields will be based on the order in
the FieldDefinition collection. If an application programmer does not
care about the order of some of the fields and does not care about
enhancing the metadata of the fields, then the pipe will delegate field
behavior to the underlying field, and the order will be dictated by the
FieldDefinition collection first, with all remaining fields delegated in
the order that they are retrieved from the input recordset.
