# ReadonlyVisible Property

### Description

The **ReadonlyVisible** property specifies whether read-only feature
classes are shown by the control.

### Syntax

object.**ReadonlyVisible**

### Elements

**object**

Required. The **GMFeatureComboboxInput** object.

### DataType

Read-Write Boolean

### Remarks

If set to Yes, the control shows all feature classes and queries,
regardless of their read-write or read-only status. If set to No,
feature classes from read-only connections are not shown. The default is
Yes.

See [Note on Refresh Behavior](CT_GMFeatureComboboxInput_Object.htm).
