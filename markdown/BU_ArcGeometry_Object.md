# ArcGeometry Object

### Description

The **ArcGeometry** object represents a circular arc in some plane in 3D
space and supports a start point, end point, radius, greater than pi
flag, and normal unit vector.

The arc start and end points can be returned or set through the
**Start** property and the **End** property, respectively. Each property
points to a **Point** object. The arc radius is a **Double** which can
be returned or set through the **Radius** property.

The greater-than-pi flag is a **Boolean** which specifies whether the
sweep angle of the arc is bigger or smaller than a semicircle. It can be
returned or set thought the **GreaterThanPi** property.

The plane of the arc is defined by the normal unit vector which can be
returned or set with the **Normal** property. The normal is a **Vector**
object which defaults to 0, 0, 1.
