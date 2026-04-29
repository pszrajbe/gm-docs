# RecordSet Property

### Description

The **RecordSet** property indicates the GRecordset object containing
the fields to display on the Properties control.

### Syntax

object.**RecordSet**

### Elements

**object**

Required. The **CustomPropertiesAdvisor** object.

### DataType

Read-only Object

### Remarks

The **Bookmark** property of the GRecordset object must already be set
to the record to populate. Also, if the record is to be edited, the
**Edit** method must have been called.
