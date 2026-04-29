# PlacementMode Property

### Description

The **PlacementMode** property dictates the specific geometry to be
generated and how it is to be collected.

Select the **Constant** button for a list of constant values and names.

### Syntax

object.**PlacementMode**

### Elements

**object**

Required. The **GeometryPlacementService** object.

### DataType

Read-Write long

### Remarks

The **PlacementMode** defaults to *gmgpsPolylineByMultiplePoints*.

The following table specifies which placement modes are valid with each
placement type.

  ------------------------------------------------ ------------ ---------- --------- ------------- -------- -------- ---------
  **PlacementType** **PlacementMode**\             Primitive\   *Comp.     *Comp.    Collection\   Auto     Auto     Auto
                                                                Linear*\   Areal*\                 Point\   Area\    Linear\

  ***gmgpsPointByPoint\***                         ****X\       \          \         X\            X\       \        \

  ***gmgpsOrientedPointByPointAndAngle\***         ****X\       \          \         X\            X\       \        \

  ***gmgpsOrientedPointByTwoPoints\***             ****X\       \          \         X\            X\       \        \

  ***gmgpsOrientedPointBySegmentAngle\***          ****X\       \          \         X\            X\       \        \

  ***gmgpsLineByTwoPoints\***                      ****X\       X\         X\        X\            \        X\       X\

  ***gmgpsPolylineByMultiplePoints\***             ****X\       X\         X\        X\            \        X\       X\

  ***gmgpsPolylineByMultipleOrthogonalPoints\***   ****X\       X\         X\        X\            \        X\       X\

  ***gmgpsPolylineByAngle\***                      ****X\       X\         X\        X\            \        X\       X\

  ***gmgpsPolylineByAbsoluteAngle\***              ****X\       X\         X\        X\            \        X\       X\

  ***gmgpsArcByThreePoints\***                     ****X\       X\         X\        X\            \        X\       X\

  ***gmgpsArcByDynamicMidpoint\***                 ****X\       X\         X\        X\            \        X\       X\

  ***gmgpsArcByCenter\***                          ****X\       X\         X\        X\            \        X\       X\

  ***gmgpsRectangleByTwoPoints\***                 ****X\       \          \         X\            \        X\       \

  ***gmgpsRectangleByTwoPointsAndAngle\***         ****X\       \          \         X\            \        X\       \

  ***gmgpsRectangleByThreePoints\***               ****X\       \          \         X\            \        X\       \

  ***gmgpsPolygonByMultiplePoints\***              ****X\       \          \         X\            \        X\       \

  ***gmgpsPolygonByMultipleOrthogonalPoints\***    ****X\       X\         X\        X\            \        X\       X\

  ***gmgpsPolygonByAngle\***                       ****\        \          X\        X\            \        X\       \

  ***gmgpsPolygonByAbsoluteAngle\***               ****\        \          X\        X\            \        X\       \

  ***gmgpsTextPointByPointTextAndAngle\***         ****X\       \          \         X\            \        \        \

  ***gmgpsRichTextByPointRichTextAndAngle\***      ****X\       \          \         X\            \        \        \
  ------------------------------------------------ ------------ ---------- --------- ------------- -------- -------- ---------

The following table summarizes which types of properties are used with
each placement mode.

  ------------------------------------------------ -------- ------------- ---------- -------- ------------- ------------ --------------------
  **Properties PlacementMode**\                    Snap\    Coincident\   AutoPan\   Angle\   Alignment/\   TangentOn\   SegmentByLengthOn\
                                                                                              Text\                      

  ***gmgpsPointByPoint\***                         ****X\   \             X\         \        \             \            \

  ***gmgpsOrientedPointByPointAndAngle\***         ****X\   \             X\         X\       \             \            \

  ***gmgpsOrientedPointByTwoPoints\***             ****X\   \             X\         \        \             \            \

  ***gmgpsOrientedPointBySegmentAngle\***          ****X\   \             X\         \        \             \            \

  ***gmgpsLineByTwoPoints\***                      ****X\   X\            X\         \        \             \            X\

  ***gmgpsPolylineByMultiplePoints\***             ****X\   X\            X\         \        \             X\           X\

  ***gmgpsPolylineByMultipleOrthogonalPoints\***   ****X\   \             X\         \        \             \            X\

  ***gmgpsPolyLineByAngle\***                      ****X\   \             X\         X\       \             \            X\

  ***gmgpsPolyLineByAbsoluteAngle\***              ****X\   \             X\         X\       \             \            X\

  ***gmgpsArcByThreePoints\***                     ****X\   X\            X\         \        \             X\           X\

  ***gmgpsArcByDynamicMidpoint\***                 ****X\   X\            X\         \        \             X\           X\

  ***gmgpsArcByCenter\***                          ****X\   X\            X\         \        \             X\           X\

  ***gmgpsRectangleByTwoPoints\***                 ****X\   \             X\         \        \             \            \

  ***gmgpsRectangleByTwoPointsAndAngle\***         ****X\   \             X\         X\       \             \            \

  ***gmgpsRectangleByThreePoints\***               ****X\   \             X\         \        \             \            X\

  ***gmgpsPolygonByMultiplePoints\***              ****X\   X\            X\         \        \             X\           X\

  ***gmgpsPolygonByMultipleOrthogonalPoints\***    ****X\   \             X\         \        \             \            X\

  ***gmgpsPolygonByAngle\***                       ****X\   \             X\         X\       \             \            X\

  ***gmgpsPolygonByAbsoluteAngle\***               ****X\   \             X\         X\       \             \            X\

  ***gmgpsTextPointByPointTextAndAngle\***         ****X\   \             X\         X\       X\            \            \

  ***gmgpsRichTextByPointRichTextAndAngle\***      ****X\   \             X\         X\       X\            \            \
  ------------------------------------------------ -------- ------------- ---------- -------- ------------- ------------ --------------------
