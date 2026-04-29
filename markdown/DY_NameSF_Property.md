# Name Property

### Description

The **Name** property specifies the name of the style folder. The name
must be unique within the collection.

### Syntax

object.**Name**

### Elements

**object**

Required. The **StyleFolder** object.

### DataType

Read-Write String

### Remarks

The **Name** property is required if stored in a **StyleFolders**
collection. If the **StyleFolder** is a part of a **StyleFolders**
collection and the user sets the **Name** property, it will fail if the
name is not unique within the collection.
