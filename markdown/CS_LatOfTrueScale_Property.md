# LatOfTrueScale Property

### Description

The **LatOfTrueScale** property uses a Double value to set or return the
latitude of true scale projection parameter. This property is always in
radians with positive values increasing towards north.

The **LatOfTrueScale** property can be set or referenced only if the
latitude of true scale parameter is a valid parameter of the currently
assigned projection algorithm. Referencing or attempting to set the
property for non-applicable projection algorithms results in an error.
The latitude of true scale parameter is applicable when the projection
algorithm is defined as Mercator, North or South Polar Stereographic, or
Universal Polar Stereographic. Latitude of true scale is also applicable
when the projection algorithm is defined as Stereographic and the
latitude of origin is at either the north or south pole.

------------------------------------------------------------------------

**Note:** Some projection algorithms may not accept a change in the
property value. In this case, the property ignores the newly assigned
value and retains the preset value.

------------------------------------------------------------------------

Values accepted by the **LatOfTrueScale** property fall within a preset
range. Values outside of this range produce an error. In this case, the
property retains its last valid value. The preset range varies depending
on the projection algorithm. For example, the North Polar Stereographic
projection algorithm only accepts values within the range of 0
to![](CS_00000025.gif){border="0" width="29" height="16"}radians.
Conversely, the South Polar Stereographic projection algorithm only
accepts values within the range of 0 to![](CS_00000026.gif){border="0"
width="37" height="16"}radians.

### Syntax

object.**LatOfTrueScale**

### Elements

**object**

Required. The **ProjSpace** object.

### DataType

Read-write Double

### Remarks

Depending on the currently assigned projection algorithm, changing the
**LatOfTrueScale** property value may change additional property values.
Often a change in the latitude of true scale will produce a change in
the scale reduction factor and vice versa.

The [**ProjAlgorithmVal**](CS_ProjAlgorithmVal_Property.htm) or
[**ProjAlgorithmStr**](CS_ProjAlgorithmStr_Property.htm) property
automatically sets the **LatOfTrueScale** property to a predefined
default value (providing that the **LatOfTrueScale** property is valid
for the algorithm). Therefore, resetting either of these projection
algorithm properties after changing the **LatOfTrueScale** property
value resets the **LatOfTrueScale** property to its predefined value.

The Universal Polar Stereographic projection presets the
**LatOfTrueScale** property (based upon the chosen hemisphere). For this
projection the property is read-only.
