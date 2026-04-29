# OrientedPointGeometry Object

### Description

The **OrientedPointGeometry** object consists of a single point and an
orientation vector. The point is stored as a **Point** object in the
**Origin** property. The coordinates for the origin can be returned or
modified through the **X**, **Y**, and **Z** properties of the **Point**
object. The orientation is stored as a **Vector** object in the
**Orientation** property. The components of the orientation vector can
be returned or modified through the **I**, **J**, and **K** properties
of the **Vector** object.

### Remarks

Typically, the **OrientedPointGeometry** object is rendered in a Map
View with a style object that shows orientation (such as a
**SymbolFontStyle** or a **BitmapStyle** object). The orientation vector
determines the direction in which the symbol or bitmap for the
**OrientedPointGeometry** object is rendered. The following illustration
shows a point feature symbolized with two different orientation vectors:

![](Vector.gif){border="0" width="450" height="250"}
