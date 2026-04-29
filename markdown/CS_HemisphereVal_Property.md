# HemisphereVal Property

### Description

The **HemisphereVal** property specifies the hemisphere parameter for
the Universal Polar Stereographic (UPS), Universal Transverse Mercator
(UTM), and UTM with Easting Zone Prefix projection algorithms as an
enumerated type.

### Syntax

object.**HemisphereVal**

### Elements

**object**

Required. The **ProjSpace** object.

### DataType

Read-write CSGeographicHemisphereSelectionConstants enum

### Remarks

Valid values are *csghsNorthern* and *csghsSouthern*. Attempts to use
this property with projections other than UPS or UTM (either variant)
will produce an error. The default value at object creation is undefined
because at object creation the projection algorithm is not set to one of
the values which defines the property. Setting the projection algorithm
to UPS or either UTM intializes **HemisphereVal** to *csghsNorthern*.
