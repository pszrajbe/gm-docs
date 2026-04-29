# PlacementType Property

### Description

The **PlacementType** property is used in conjunction with
**PlacementMode**. It defines the type of geometry to place. It also
limits which **PlacementModes** are valid.

Select the **Constant** button for a list of constant values and names.

### Syntax

object.**PlacementType**

### Elements

**object**

Required. The **GeometryPlacementService** object.

### DataType

Read-Write long

### Remarks

The **PlacementType** defaults to *gmgpsPrimitive*.

Any **PlacementType** can be set before the **BeginGeometry**. When
**BeginGeometry** is called, the **PlacementType** and **PlacementMode**
values must be valid (see the table below). Also, note that between the
**BeginGeometry** and **EndGeometry** methods, the **PlacementType**
property can not be reset.

See the [**Placement Mode**](DG_PlacementMode_property.htm) property for
a table that specifies which **PlacementModes** are valid with each
**PlacementType**.
