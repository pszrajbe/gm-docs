# Expression Property

### Description

The **Expression** property returns or sets the expression to be
evaluated by the functional attribute subsystem. The expression can be
just a field name.

### Syntax

object.**Expression**

### Elements

**object**

Required. The **AnimationProperty** object.

### DataType

Read-Write String

### Remarks

If an expression is given, it is used in place of the **Value**
property. The expression is evaluated by the Functional Attribute
subsystem. If the value that is retrieved from this subsystem is Null or
Empty, the value for the property is then retrieved from the **Value**
property.
