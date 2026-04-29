# ReadOnlyVisible Property

### Description

The **ReadOnlyVisible** property value determines if the feature classes
from read-only connections (and read-only connections themselves) will
be displayed.

### Syntax

object.**ReadOnlyVisible**

### Elements

**object**

Required. The **FeatureTreeviewServiceDotNet** object.

### DataType

Read-Write Boolean

### Remarks

The default value is True.

This property operates only on feature classes.

If True, both read-only and read-write connections (if visible) and
their feature classes will be populated; otherwise, only Read-Write
connections and their feature classes will be populated (subject to
**ItemsVisible** and **GeometryTypesVisible** property masks).

Queries are populated under both *Categories* and *Queries* nodes (if
they are visible), regardless of this property and of the type of
connection/feature class they are based on (for performance reasons).
Queries can be hidden only by setting the **ItemsVisible** mask
appropriately.

Note that

FeatureTreeviewServiceDotNet

works with .NET controls.
