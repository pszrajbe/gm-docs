# Expression Property

### Description

The **Expression** property returns or sets the expression to be
evaluated by the Functional Attribute subsystem. The expression can be
just a field name.

### Syntax

object.**Expression**

### Elements

**object**

Required. The **StyleProperty** object.

### DataType

Read-Write String

### Remarks

If an expression is given, it is used in place of the **Value**
property. The expression is evaluated by the Functional Attribute
subsystem. If the value retrieved from the Functional Attribute
subsystem is Null or empty, the value for the property is retrieved from
the **Value** property.
