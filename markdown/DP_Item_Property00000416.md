# Item Property

### Description

The **Item** property returns a FieldDefinition from the collection. The
item returned is determined by the *vIndex* parameter.

### Syntax

object.**Item *(vIndex)***

### Elements

**object**

Required. The **FieldDefinitions** object.

**VIndex**

***I/O***: Input ***R/O***: Required ***DataType***: Variant\
***Description***:

### DataType

Read-only FieldDefinition

### Remarks

The parameter *vIndex* can be a numerical value identifying a position
in the collection or an InputName of a FieldDefinition in the
collection. Item is the default property of the FieldDefinition
collection. If vIndex is invalid (does not represent an item in the
collection), a null is returned. The collection indexing is 1-based.
