# LoggingEnabled Property

### Description

The **LoggingEnabled** property indicates whether subsequent database
modifications are recorded by the **UndoRedoService**.

### Syntax

object.**LoggingEnabled**

### Elements

**object**

Required. The **UndoRedoService** object.

### DataType

Read-Write Boolean

### Remarks

You can temporarily disable the service by setting the
**LoggingEnabled** property to **False**. A typical use for this
property is to temporarily disable the service in the middle of a group
(between calls to the **BeginGroup** and **EndGroup** methods). This
prevents certain database modifications from being part of the current
Modification Group. You then can set the property back to **True** after
you make those modifications. The default value is **True**.
