# GeomHeightOrigin Property

### Description

The **GeomHeightOrigin** property uses a Double value to set or return
the geometric height of origin projection parameter value. This property
is always in meters with positive values increasing towards up. It is
the height above the ellipsoid of the geographic origin of the
projection.

The **GeomHeightOrigin** property can only be set or referenced if the
currently assigned projection algorithm is Local Space Rectangular (the
only projection algorithm for which it is a valid parameter).
Referencing or attempting to set the property for non-applicable
projection algorithms results in an error.

### Syntax

object.**GeomHeightOrigin**

### Elements

**object**

Required. The **ProjSpace** object.

### DataType

Read-write Double

### Remarks

The [**ProjAlgorithmVal**](CS_ProjAlgorithmVal_Property.htm) or
[**ProjAlgorithmStr**](CS_ProjAlgorithmStr_Property.htm) property
automatically sets the **GeomHeightOrigin** property to a predefined
default value (providing that the **GeomHeightOrigin** property is valid
for the algorithm). Therefore, resetting either of these projection
algorithm properties after changing the **GeomHeightOrigin** property
value resets the **GeomHeightOrigin** property to its predefined value.
