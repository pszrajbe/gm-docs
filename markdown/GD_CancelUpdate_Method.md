# CancelUpdate Method

### Description

The **CancelUpdate** method cancels any pending updates for the
**GRecordset** object represented by the object placeholder. The
**CancelUpdate** method cannot be called unless the **EditMode**
property indicates that an **AddNew** or **Edit** method is in effect.

### Syntax

object.**CancelUpdate**

### Elements

**object**

Required. The **GRecordset** object.

### Remarks

If the **Update** method has not been executed, the **CancelUpdate**
method cancels any changes made since applying the **Edit** or
**AddNew** method. To determine if there is a pending operation that can
be canceled, use the [**EditMode**](GD_EditMode_Property.htm) property.
