# Holes Property

### Description

The **Holes** property is a pointer to the **GeometryCollection** object
owned by the **BoundaryGeometry** object. Methods and properties for the
**GeometryCollection** object extend to the **BoundaryObject** object
through the **Holes** property. Therefore, geometry objects representing
holes in the area defined by the exterior object can be added, removed,
and individually returned through the **Holes** property.

### Syntax

object.**Holes**

### Elements

**object**

Required. The **BoundaryGeometry** object.

### DataType

Read-only **GeometryCollection** object
