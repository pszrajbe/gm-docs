# GeomHeightPoint2 Property

### Description

The **GeomHeightPoint2** property uses a Double value to set or return
the geometric height of point 2 projection parameter value. This
property is always in meters with positive values increasing towards up.
It is the geometric height of the second of two points used to define
the orientation of the X-axis of the Local Space Rectangular (LSR)
projection.

The **GeomHeightPoint2** property can only be set or referenced if the
currently assigned projection algorithm is Local Space Rectangular and
the azimuth definition mode is *csadmByTwoPoints*. Referencing or
attempting to set the property for non-applicable configurations results
in an error.

### Syntax

object.**GeomHeightPoint2**

### Elements

**object**

Required. The **ProjSpace** object.

### DataType

Read-write Double

### Remarks

Changing the **GeomHeightPoint2** property value may change additional
property values, such as the **AzimuthAng** property.

The [**ProjAlgorithmVal**](CS_ProjAlgorithmVal_Property.htm) or
[**ProjAlgorithmStr**](CS_ProjAlgorithmStr_Property.htm) property
automatically sets the **GeomHeightPoint2** property to a predefined
default value (providing that the **GeomHeightPoint2** property is valid
for the algorithm). Therefore, resetting either of these projection
algorithm properties after changing the **GeomHeightPoint2** property
value resets the **GeomHeightPoint2** property to its predefined value.

For the Local Space Rectangular projection algorithm changing the
azimuth definition mode from *csadmDirect* to *csadmByTwoPoints* causes
the **GeomHeightPoint2** property to be set to the geometric height of a
point on the LSR tangent plane one hundred kilometers away from the
origin along the X-axis.
