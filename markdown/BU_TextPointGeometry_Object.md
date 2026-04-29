# TextPointGeometry Object

### Description

The **TextPointGeometry** object consists of an origin point, text
(formatted as rich or ordinary text), an indicator of how the text is
formatted, a rotation angle, an alignment, and a normal unit vector.

The origin point is stored as a **Point** object in the **Origin**
property. The coordinates for the origin can be returned or modified
through the **X**, **Y**, and **Z** properties of the **Point** object.

The normal unit vector is stored as a **Vector** object in the
**Normal** property. The components of the normal unit vector can be
returned or modified through the **I**, **J**, and **K** properties of
the **Vector** object.

All **TextPointGeometry** objects have an angle of rotation. The
rotation and the normal unit vector are calculated in relation to the
origin point.

A feature stored as a **TextPointGeometry** object is rendered at the
stored rotation and normal unit vector. The amount of rotation (in
degrees) is read from storage and is applied counter-clockwise from the
origin point. Likewise, the normal unit vector is read from storage and
applied to the feature.

Properties for the **TextPointGeometry** object provide the following
information and controls:

- Set or return the origin point.
- Set or return the alignment (relative to the origin point).
- Set or return the amount of rotation.
- Set or return the normal unit vector.
- Accept or expose text as either ordinary or rich text.

### Remarks

By default, the angle of rotation is zero degrees and the normal unit
vector is 0, 0, 1.
