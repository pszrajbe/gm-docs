# StyleDefinitions Property

### Description

The **StyleDefinitions** property returns a **StyleDefinitions** object
that holds the style sub-definitions.

### Syntax

object.**StyleDefinitions** as **StyleDefinitions**

### Elements

**object**

Required. The **StyleDefinition** object.

### DataType

Read-Only **StyleDefinitions**

### Remarks

The property is read-only, but the collection is read-write. You can
add, remove, or modify any **StyleDefinition** object in this
collection.

Behavioral notes:

- Although a **StyleDefinition** may contain subordinate
  **StyleDefinitions** while also having its own **StyleProperties**,
  the **StyleProperties** related to the display are ignored if there
  are **StyleDefinitions** because only the leaf nodes in the tree are
  processed for drawing.
