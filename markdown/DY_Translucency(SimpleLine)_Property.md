# Translucency (SimpleLine) Property

### Description

The **Translucency (SimpleLine)** property specifies the translucency
value to be applied to the **Color** property in conjunction with its
background. This provides the ability to have see-through objects. The
Behavior Type is Constant or Dynamic, the Node Location is Leaf node,
the Animation is Standard and Ramped, and the default value is 0.

### DataType

Long

### Remarks

The range of values for this property is 0-100, where 0 is the default
(completely opaque).

For 3D styles, the **Translucency** property applies when using either
the **Color** or **SideTexture** properties. This property will be
ignored if the **3DObject** property is populated.
