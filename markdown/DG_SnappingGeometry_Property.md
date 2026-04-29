# SnappingGeometry Property

### Description

The **SnappingGeometry** property defines the geometry object that is
being digitized. This property is used for determining the geometry type
(for example, line vs. arc) in the algorithm for calculating
**OnTangent** snap and **OnPerpendicular** snap. If this property is not
set, the algorithm computes a line snapping geometry using the
**InputPoint** argument passed into the **SnapToGeometry** method and
the **AnchorPoint** property.

### Syntax

object.**SnappingGeometry**

### Elements

**object**

Required. The **AdvancedSnapService** object.

### DataType

Write-only Object

### Remarks
