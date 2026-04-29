# GroupIsActive Property

### Description

The **GroupIsActive** property indicates whether a Modification Group
has been started by a call to the **BeginGroup** method.

### Syntax

object.**GroupIsActive**

### Elements

**object**

Required. The **UndoRedoService** object.

### DataType

Read-only Boolean

### Remarks

This property has a value of **True** after a call to the **BeginGroup**
method and remains **True** until you call the **EndGroup** method.
After you call the **EndGroup** method the value is **False** (until the
next call to the **BeginGroup** method).
