# ProjAlgorithmStr Property

### Description

The **ProjAlgorithmStr** property sets the projection algorithm used by
the **RefSpaceMgr** object by specifying a character string from a
standard list of projection algorithm string names. The **RefSpaceMgr**
object uses the projection algorithm to transform coordinates between
the geographic and projected reference spaces. This property also
returns the character string for the currently assigned projection
algorithm.

If using the **ProjAlgorithmStr** property to set the projection
algorithm, the string assigned to this property must be an alpha-numeric
character string that matches an internal designation. The
**ProjSpace.ProjAlgorithmStrings.Item** method returns the character
string for any item in the projection algorithm strings collection. The
**ProjAlgorithmStr** property and the **ProjAlgorithmStrings**
collection currently do not support internationalization.

------------------------------------------------------------------------

**Note:** The ellipsoid defined in the **GeogSpace** along with various
projection parameters definied in the **ProjSpace** are used to
transform coordinates between the geographic and projected reference
spaces.

------------------------------------------------------------------------

### Syntax

object.**ProjAlgorithmStr**

### Elements

**object**

Required. The **ProjSpace** object.

### DataType

Read-write String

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
