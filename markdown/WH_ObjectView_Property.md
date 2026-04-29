# ObjectView Property

### Description

The **ObjectView** property stores the view associated with the object
that is added to the **Document.SelectedObjects** collection.

### Syntax

object.**ObjectView**

### Elements

**object**

Required. The **DocSelectedObjects** object.

### DataType

Read-only Object

### Remarks

This property is optional and does not participate in persistence. It is
used to designate the view in which the selection process originated
(primarily when objects are added or removed via notification). If the
property is unpopulated, the selection process continues normally.
