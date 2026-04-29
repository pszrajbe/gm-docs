# GeometryTypesVisible Property

### Description

The **GeometryTypesVisible** property specifies which geometry types are
shown by the control.

### Syntax

object.**GeometryTypesVisible**

### Elements

**object**

Required. The **GMFeatureComboboxInput** object.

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

See [Note on Refresh Behavior](CT_GMFeatureComboboxInput_Object.htm).
