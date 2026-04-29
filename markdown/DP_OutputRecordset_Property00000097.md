# OutputRecordset Property

### Description

The **OutputRecordset** property generates the output recordset, which
contains all of the original fields contained in the input recordset as
well as the *CustomFieldsService*-provided fields. The definition and
content of these fields is defined in the **IGMCustomFieldsService**
interface.

### Syntax

object.**OutputRecordset**

### Elements

**object**

Required. The **CustomFieldsPipe** object.

### DataType

Read-only GRecordset object

### Remarks

The output recordset is generated automatically when the
**OutputRecordset** property is referenced. Therefore, all required
properties *which do not have defaults* must be set before referencing
this property.
