# Distance Property

### Description

The **Distance** property specifies the distance, in the GeoWorkspace
unit of measure, used in *distance along feature temporary placement*
mode.

### Syntax

object.**Distance**

### Elements

**object**

Required. The **GeometryPlacementService** object.

### DataType

Read-Write Double

### Remarks

Distance defaults to 0.

A **Distance** of 0 results in a point generated at the snap point. See
the **DistanceAlongFeatureDirection** property for information about how
the two properties interact.
