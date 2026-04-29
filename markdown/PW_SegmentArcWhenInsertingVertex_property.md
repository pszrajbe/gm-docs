# SegmentArcWhenInsertingVertex Property

### Description

If the snapped feature is an arc, and the other properties and
conditions specify to add a coincident vertex, the
**SegmentArcWhenInsertingVertex** property specifies whether or not to
convert the arc to a composite polyline geometry of two arcs with a
common endpoint at the snap point.

### Syntax

object.**SegmentArcWhenInsertingVertex**

### Elements

**object**

Required. The **UpdateSnappedFeatureOptions** object.

### DataType

Read-Write Boolean

### Remarks

Optional; the default value is False. If the value is set to False, and
the snapped feature is an arc, a coincident vertex is never added (the
arc is not converted).
