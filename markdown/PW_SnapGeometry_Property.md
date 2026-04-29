# SnapGeometry Property

### Description

The **SnapGeometry** property specifies the actual geometry in which the
snap point is located.

### Syntax

object.**SnapGeometry**

### Elements

**object**

Required. The **SnapResult** object.

### DataType

Read-Write Geometry

### Remarks

If the **ParentGeometry** is not a simple geometry, the **SnapGeometry**
and the **ParentGeometry** will differ. For example, if the
**ParentGeometry** is a Boundary, the **SnapGeometry** might be an
interior hole (polygon).
