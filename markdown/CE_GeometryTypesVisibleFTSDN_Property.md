# GeometryTypesVisible Property

### Description

The **GeometryTypesVisible** property value determines the feature
classes to display based on their Geometry types. Feature classes with
or without geometry can be selectively added to the treeview. Feature
classes with geometry can further be filtered based on their geometry
subtypes.

### Syntax

object.**GeometryTypesVisible**

### Elements

**object**

Required. The **FeatureTreeviewServiceDotNet** object.

### DataType

Read-Write Bitmask (Integer)

### Remarks

Default value: 255 (show feature classes of all geometry types).

The following are the mask values:

- *gmmtPoint* = 1\
- *gmmtLinear* = 2\
- *gmmtAreal* = 4\
- *gmmtAnySpatial* = 8\
- *gmmtCoverage* = 16\
- *gmmtGraphicsText* = 32\
- *gmmtNonGraphic* = 64\
- *gmmtGraphic* = 128\

They can be or-ed (\|) to display specific types of feature classes.
(For example, to display point and linear feature classes, the mask
value should be *gmmtPoint* \| *gmmtLinear*).

This mask applies only to feature classes and spatial filter reference
features, both categorized and uncategorized. It cannot be applied to
queries, categorized queries, and queues for performance reasons.

Note that

FeatureTreeviewServiceDotNet

works with .NET controls.
