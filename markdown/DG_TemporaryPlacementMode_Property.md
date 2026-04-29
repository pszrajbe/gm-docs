# TemporaryPlacementMode Property

### Description

The **TemporaryPlacementMode** property indicates how to digitize the
next point, depending on the setting, after which the default digitizing
is resumed for the selected **PlacementMode**.

Select the **Constant** button for a list of constant values and names.

### Syntax

object.**TemporaryPlacementMode**

### Elements

**object**

Required. The **GeometryPlacementService** object.

### DataType

Read-Write Long

### Remarks

TemporaryPlacementMode defaults to *gmgpsDefaultPlacement*.

The following table specifies which temporary placement modes are valid
with each placement type.

  ------------------------------------------ ------------ ---------- --------- ------------- -------- -------- ---------
  **PlacementType**                          Primitive\   *Comp.     *Comp.    Collection\   Auto     Auto     Auto
  **TemporaryPlacementMode**\                             Linear*\   Areal*\                 Point\   Area\    Linear\

  ***gmgpsDefaultPlacement\***               ****X\       X\         X\        X\            X\       X\       X\

  ***gmgpsVertexByDistanceAlongFeature\***   ****X\       X\         X\        X\            X\       X\       X\

  ***gmgpsVertexPerpendicularFrom\***        ****X\       X\         X\        X\            \        X\       X\

  ***gmgpsVertexPerpendicularTo\***          ****X\       X\         X\        X\            \        X\       X\

  ***gmgpsGeometryByCoincidence\***          ****X\       X\         X\        X\            \        X\       X\

  ***gmgpsCloseOrthogonal\***                ****X\       X\         X\        X\            \        X\       X\
  ------------------------------------------ ------------ ---------- --------- ------------- -------- -------- ---------

The following table summarizes which types of properties are used with
each temporary placement mode.

  ------------------------------------------ -------- ------------- ---------- -------- ------------- ------------ --------------------
  **Properties TemporaryPlacementMode**\     Snap\    Coincident\   AutoPan\   Angle\   Alignment/\   TangentOn\   SegmentByLengthOn\
                                                                                        Text\                      

  ***gmgpsDefaultPlacement\***               ****X\   X\            X\         X\       X\            X\           X\

  ***gmgpsVertexByDistanceAlongFeature\***   ****X\   \             X\         \        \             \            \

  ***gmgpsVertexPerpendicularFrom\***        ****X\   \             X\         \        \             \            X\

  ***gmgpsVertexPerpendicularTo\***          ****X\   \             X\         \        \             \            X\

  ***gmgpsGeometryByCoincidence\***          ****\    \             \          \        \             \            \

  ***gmgpsCloseOrthogonal\***                ****\    \             X\         \        \             \            \
  ------------------------------------------ -------- ------------- ---------- -------- ------------- ------------ --------------------

Setting the **TemporaryPlacementMode** property to
**gmgpsGeometryByCoincidence** checks the
**TemporaryCoincidentGeometry** collection to avoid enabling the
temporary placement mode if the collection is empty.
