# SnappingRecordset Property

### Description

The **SnappingRecordset** property specifies the recordset of the
feature from which the Snap Operation is defined. It is not used by the
operation itself, but is provided because custom event handler objects
may want this information.

### Syntax

object.**SnappingRecordset**

### Elements

**object**

Required. The **CustomSnapAdvisor** object.

### DataType

Read-Only **GRecordset**

### Remarks

The **SnappingRecordset** property is set on the **SnapAdvisor** so that
it can in turn be set on the **CustomSnapAdvisor** to allow the custom
event handler objects to obtain the feature which is performing the
snap.
