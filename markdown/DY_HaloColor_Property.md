# HaloColor Property

### Description

The **HaloColor** property specifies a color to be used in creating a
halo around a text object. The Behavior Type is Constant or Dynamic, the
Node Location is Leaf node, the Animation is Standard and Ramped, and
the default value is NULL.

### DataType

Long (COLORREF)

### Remarks

The **HaloColor** property is ignored if the **HaloWidth** property is
0, if the **HaloTranslucency** property is 100, or if the **HaloColor**
is not provided or is NULL.

For 3D styles, this property is not supported and will be ignored.
