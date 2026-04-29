# Exterior Property

### Description

The **Exterior** property sets or gets the geometry object that serves
as the exterior boundary geometry. Typically, the exterior object is a
**PolygonGeometry** object and encompasses all of the hole objects.

### Syntax

object.**Exterior**

### Elements

**object**

Required. The **BoundaryGeometry** object.

### DataType

Read-write geometry object

### Remarks

The object assigned to the **Exterior** property must be created
external to the **BoundaryGeometry** object. The exterior object is then
assigned to the **Exterior** property by using the **Set** method.
