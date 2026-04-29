# HemisphereStr Property

### Description

The **HemisphereStr** property specifies the hemisphere parameter for
the Universal Polar Stereographic (UPS), Universal Transverse Mercator
(UTM), and UTM with Easting Zone Prefix projection algorithms as a
string. It validates input against localizable resource strings.

------------------------------------------------------------------------

### Syntax

object.**HemisphereStr**

### Elements

**object**

Required. The **ProjSpace** object.

### DataType

Read-write String

### Remarks

The acceptable values for this property in U.S. English are *Northern*
and *Southern*. Attempts to use this property with projections other
than UPS or UTM (either variant) will produce an error. The default
value at object creation is undefined because at object creation the
projection algorithm is not set to one of the values which defines the
property. Setting the projection algorithm to UPS or either UTM
intializes **HemisphereStr** to *Northern*.
