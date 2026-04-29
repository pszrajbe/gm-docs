# AzimuthAng Property

### Description

The **AzimuthAng** property uses a double precision value (in radians)
to set or get the azimuth angle projection parameter. The value is
always measured positive clockwise from north.

The **AzimuthAng** property is applicable to certain oblique projection
algorithms where it defines the azimuth of the central line of the
projection and to the Local Space Rectangular (LSR) projection where it
defines the azimuth of the projection\'s X-axis. Referencing or
attempting to set this property for non-applicable projection algorithms
results in an error. For the Laborde, Oblique Mercator, preset Hungarian
(EOV and Oblique Cylindric), and preset Switzerland LV projection
algorithms the azimuth is defined at the map center. For the Rectified
Skew Orthomorphic projection algorithm the azimuth is defined at the
skew origin. For the Local Space Rectangular projection algorithm the
azimuth is defined at the projection origin.

------------------------------------------------------------------------

**Note:** Some projection algorithms may not accept a change in the
property value (the value is preset). In this case, the property ignores
the newly assigned value and retains the preset value.

------------------------------------------------------------------------

### Syntax

object.**AzimuthAng**

### Elements

**object**

Required. The **ProjSpace** object.

### DataType

Read-write Double.

### Remarks

Depending on the currently assigned projection algorithm, changing the
**AzimuthAng** property value may change additional property values.

For the Local Space Rectangular and Oblique Mercator projection
algorithms the **AzimuthAng** property is read-write when the value of
the **AzimuthDefinitionMode** property is *csadmDirect* and is read-only
when the value of the **AzimuthDefinitionMode** property is
*csadmByTwoPoints*.

For both Switzerland LV projection algorithms and for any of the preset
Hungarian projections the **AzimuthAng** property is preset to the
radian equivalent of 90 degrees and is read-only.

For each of the two State Plane Coordinate System projections, this
property is available in the single case of the Alaska 1 zone, where the
underlying projection algorithm is Oblique Mercator and the property is
read-only.

The [**ProjAlgorithmVal**](CS_ProjAlgorithmVal_Property.htm) or
[**ProjAlgorithmStr**](CS_ProjAlgorithmStr_Property.htm) property
automatically sets the **AzimuthAng** property to a predefined default
value when the algorithm is set to a value for which azimuth angle is a
valid parameter. Therefore, resetting either of these projection
algorithm properties after changing the **AzimuthAng** property value
resets the **AzimuthAng** property to its predefined default value.
