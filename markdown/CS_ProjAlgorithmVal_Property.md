# ProjAlgorithmVal Property

### Description

The **ProjAlgorithmVal** property sets the projection algorithm used by
the **RefSpaceMgr** object by assigning a predefined projection
algorithm constant to the property. This property also returns the value
for the currently assigned projection algorithm constant. Select the
**Constant** button for a list of acceptable constants.

------------------------------------------------------------------------

**Note:** The ellipsoid defined in the **GeogSpace** along with various
projection parameters definied in the **ProjSpace** are used to
transform coordinates between the geographic and projected reference
spaces.

------------------------------------------------------------------------

### Syntax

object.**ProjAlgorithmVal**

### Elements

**object**

Required. The **ProjSpace** object.

### DataType

Read-write Constant

### Remarks

Projection parameter values (such as the latitude of origin) are
assigned predefined default values depending on the specified projection
algorithm. The parameter values are available through corresponding
properties. For example, the first standard parallel is available
through the **StandPar1** property.

Each projection algorithm uses some but not all the parameters
associated with properties for the **ProjSpace** object. Therefore, a
property may be applicable for some projection algorithms but not
available for others.

Setting the [**ProjAlgorithmVal**](CS_ProjAlgorithmVal_Property.htm) or
[**ProjAlgorithmStr**](CS_ProjAlgorithmStr_Property.htm) property to a
new algorithm automatically resets all properties valid for the
specified projection algorithm to their preset values.

All values from the **CSProjectionAlgorithmConstants** enumeration are
valid. However the following values set the projection algorithm to a
projection for which all the necessary parameter properties do not yet
exist: *cspaChamberlinTrimetric*, *cspaGeneralPerspective*,
*cspaObliqueLambert*, *cspaSpaceObliqueMercator*, and
*cspaSpaceObliqueMercatorPS*.
