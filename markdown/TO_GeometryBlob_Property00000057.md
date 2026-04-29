# GeometryBlob Property

### Description

The **GeometryBlob** property returns a GDO geometry blob for the
spatial difference, spatial intersection, or feature, depending on the
calling object.

### Syntax

object.**GeometryBlob**

### Elements

**object**

Required. The **SpatialDifferences, SpatialIntersections,** or
**TopoFeature** object.

### DataType

Read-only VARIANT

### Remarks

All topological elements corresponding to the original feature are
returned as a part of the geometry blob, though elements of a common
dimension will have been topologically merged.

If called by **SpatialDifferences**:

The blob may be any of the geometry types output by the **TopoNode**,
**TopoEdge**, and **TopoFace** objects. The geometry type output will
always be of the same order (areal, linear, point) as the original
geometry for the feature.

If called by **SpatialIntersections**:

The blob may be any of the geometry types output by the **TopoNode**,
**TopoEdge**, and **TopoFace** objects. Its contents vary according to
the *filter* argument (spatial operator) on the
**TopoSystem.GetSpatialIntersections** method.

For any given spatial operator, the nature of the geometry returned by
the **GeometryBlob** property can be determined by examining the
upper-left 2x2 submatrix of the "Plus" matrix (see the **TopoSystem**
object). The remainder of the matrix is ignored because exteriors are
never returned, only boundaries and interiors.

If a 1 appears in the matrix, then the corresponding set intersection
geometry will be returned. If a 0 appears in the matrix, then the
corresponding set intersection geometry will not be returned.

If called by **TopoFeature**:

This property may return a NULL VARIANT if no geometries have been
input, if no input geometries have satisfied the group box filter,
and/or if no input geometries exceed the provided tolerance.
