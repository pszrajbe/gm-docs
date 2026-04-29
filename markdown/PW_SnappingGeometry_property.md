# SnappingGeometry Property

### Description

The **SnappingGeometry** property specifies the geometry object that is
being digitized or edited. It is used for determining the geometry type
(for example, line or arc) in the algorithm for calculating *OnTangent*
snap and *OnPerpendicular* snap.

### Syntax

object.**SnappingRecordset**

### Elements

**object**

Required. The **CustomSnapAdvisor** object.

### DataType

Read-Only **Object**

### Remarks

The default value is Nothing. If the **SnappingGeometry** is an arc, the
**AnchorPoint** property should be set to the origin of the arc
geometry.
