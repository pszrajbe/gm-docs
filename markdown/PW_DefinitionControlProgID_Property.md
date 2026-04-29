# DefinitionControlProgID Property

### Description

The **DefinitionControlProgID** property specifies the ProgID of a
control that can be used to visually edit the persistable properties of
this object.

### Syntax

object.**DefinitionControlProgID**

### Elements

**object**

Required. The **GPersist** interface.

### DataType

Read-Only String

### Remarks

The property can return an empty string. It is not important how this
property got set, but if a ProgID exists for this object, it can be
overridden by creating a control with the same ProgID and by registering
it.
