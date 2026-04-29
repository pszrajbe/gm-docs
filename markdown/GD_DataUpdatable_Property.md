# DataUpdatable Property

### Description

The **DataUpdatable** property indicates whether the data in the field
represented by a **GField** object is updatable. If this property is
**True**, the data can be updated.

### Syntax

object.**DataUpdatable**

### Elements

**object**

Required. The **GField** object.

### DataType

Read-only Boolean

### Remarks

Referencing the **DataUpdatable** property before the **GField** object
is appended to the **GFields** collection results in an error.

The value of the **DataUpdatable** property is controlled by the
**GField.[Attributes](GD_Attributes_Property.htm)** property and is
specified when the **GField** object is defined.
