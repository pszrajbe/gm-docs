# FeatureCount Property

### Description

If the object is a **TopoEdge**, **TopoNode**, or **TopoFace**, then the
**FeatureCount** property returns a count of the number of features with
which the edge, node, or face, respectively, is associated. Or, if the
object is a **TopoSystem**, this property returns the number of
**TopoFeatures** in this object. Finally, if the object is a
**SpatialUnions**, this property returns the number of features included
in the spatial union.

### Syntax

object.**FeatureCount**

### Elements

**object**

Required. The **TopoEdge, TopoNode, TopoFace, TopoSystem,** or
**SpatialUnions** object.

### DataType

Read-only long

### Remarks
