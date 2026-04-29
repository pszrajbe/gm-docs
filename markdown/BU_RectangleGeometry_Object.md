# RectangleGeometry Object

### Description

The **RectangleGeometry** object consists of an origin point, a height,
width, rotation angle, and a normal unit vector. The origin point is
stored as a **Point** object in the **Origin** property. The coordinates
for the origin can be returned or modified through the **X**, **Y**, and
**Z** properties of the **Point** object.

The **Height** and **Width** properties define the extent of the
**RectangleGeometry** from the origin. The **RectangleGeometry** is
planar, the plane being defined as perpendicular to the normal unit
vector. The rotation angle describes the rotation of the
**RectangleGeometry** counter-clockwise about the normal unit vector at
the origin.

The normal unit vector is stored as a **Vector** object in the
**Normal** property. The components of the normal unit vector can be
returned or modified through the **I**, **J**, and **K** properties of
the **Vector** object.

### Remarks

By default, the rotation angle is zero degrees and the normal unit
vector is 0, 0, 1.
