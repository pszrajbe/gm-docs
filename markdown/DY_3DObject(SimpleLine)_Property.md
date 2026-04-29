# 3DObject (SimpleLine) Property

### Description

The **3DObject (SimpleLine)** property specifies the file name of the 3D
object (such as City Models) to be drawn. The value of the **3DObject**
property is a String. The String value is interpreted and passed to a 3D
renderer. The Behavior Type is Constant or Dynamic, the Node Location is
Leaf node, the Animation is None, and the default value is an empty
string (denotes default use of feature geometry).

### DataType

String

### Remarks

The types of files that can be used may vary based on the requirements
of the 3D map window and may include formats such as DirectX 3D object
files (*\*.x*) and Skyline Compressed files (*\*.xpc, \*xpl*).

The use of a 3D object specified by the **3DObject** property overrides
any other specified color, texture, translucency, width, or extrusion
property values.

This property is only used for boundary styles and when the value of
**LineBoundaryOptions** is
*gmgroLineBoundaryOptionsReplaceWith3DObject*. For 2D styles, this
property is not supported and will be ignored.
