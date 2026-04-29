# Link Property

### Description

The **Link** property returns the base object from which this style
definition object is derived. The link provides a level of inheritance.

### Syntax

object.**Link** as StyleDefinition

### Elements

**object**

Required. The **StyleDefinition** object.

### DataType

Read-Only **StyleDefinition**

### Remarks

The link is created using the **CreateLink** method on the base style
definition object. If this object was not derived from another object,
this property is set to Nothing.
