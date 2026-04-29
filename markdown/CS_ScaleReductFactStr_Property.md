# ScaleReductFactStr Property

### Description

The **ScaleReductFactStr** property uses a formatted numeric string to
set or return the scale reduction factor projection parameter. This
property is a unitless, positive, non-zero numeric string.

The **ScaleReductFactStr** property can only be set or referenced if the
scale reduction factor parameter is a valid parameter of the currently
assigned projection algorithm. Referencing or attempting to set this
property for non-applicable projection algorithms results in an error.

------------------------------------------------------------------------

**Note:** Some projection algorithms may not accept a change in the
property value. In this case, the property ignores the newly assigned
value and retains the preset value.

------------------------------------------------------------------------

### Syntax

object.**ScaleReductFactStr**

### Elements

**object**

Required. The **ProjSpace** object.

### DataType

Read-write String

### Remarks

The format of the scale reduction factor string is a unitless decimal
value (such as "0.99998").

Changing the **ScaleReductFactStr** property value automatically changes
the **ScaleReductFactVal** property value. Depending on the currently
assigned projection algorithm, changing the **ScaleReductFactStr**
property value may change additional property values. For algorithms
that support the latitude of true scale paramter a change in scale
reduction factor will typically produce a change in the latitude of true
scale and vice versa.

The [**ProjAlgorithmVal**](CS_ProjAlgorithmVal_Property.htm) or
[**ProjAlgorithmStr**](CS_ProjAlgorithmStr_Property.htm) property
automatically sets the **ScaleReductFactStr** property to a predefined
default value (providing that the **ScaleReductFactStr** property is
valid for the algorithm). Therefore, resetting either of these
projection algorithm properties after changing the
**ScaleReductFactStr** property value resets the **ScaleReductFactStr**
property to its predefined value.

Setting the projection to one of the zoned projections (ARC,
Gauss-Boaga, Gauss Conformal, Gauss-Kruger, HR_HDKS, Japan Plane
Rectangular, KKJ, RT 90, SPCS, SWEREF 99, UPS, UTM) sets
ScaleReductFactStr to the value associated with the default zone. The
Bipolar Oblique Conic Conformal, British National Grid, Budapest
Stereographic, EOV, Hungarian Oblique Cylindric, Krovak, MK_TM, New
Brunswick Stereographic, New Zealand Map Grid, New Zealand Transverse
Mercator, RD (Amersfoort), SI_TM, Spherical Mercator for Visualization,
and Switzerland LV projections all preset the **ScaleReductFactStr**
property and do not allow it to be modified directly. For all of these
cases the property is read-only.
