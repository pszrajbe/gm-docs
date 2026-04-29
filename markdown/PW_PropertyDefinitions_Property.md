# PropertyDefinitions Property

### Description

The **PropertyDefinitions** property returns an array of property
definitions. The array is a two-dimensional array of name (represented
as a String) and type (represented as a Long which holds a variant-type
indicator).

### Syntax

object.**PropertyDefinitions**

### Elements

**object**

Required. The **GPersist** interface.

### DataType

Read-Only Name, Type array

### Remarks

Example:

` Public Property Persist_PropertyDefinitions() As Variant`\
`  Dim objArray(1 to 2,1 to 2) As Variant`\
`  objArray (1,1) = "Name"`\
`  objArray (1,2) = vbString`\
`  objArray (2,1) = "Enabled"`\
`  objArray (2,2) = vbBoolean`\
`  Persist_PropertyDefinitions = objArray`\
`End Property `
