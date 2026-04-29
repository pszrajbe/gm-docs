# AzimuthDefinitionMode Property

### Description

The **AzimuthDefinitionMode** property uses a constant value to set or
get the azimuth definition mode projection parameter. The parameter
specifies how the azimuth of the central line is defined for oblique
projection algorithms or how the azimuth of the X-axis is defined for
the Local Space Rectangular projection algorithm.

The **AzimuthDefinitionMode** property is applicable to only those
projection algorithms for which the **AzimuthAng** property is
applicable. Referencing or attempting to set this property for
non-applicable projection algorithms results in an error.

------------------------------------------------------------------------

**Note:** Some projection algorithms may not accept a change in the
property value (the value is preset). In this case, the property ignores
the newly assigned value and retains the preset value.

------------------------------------------------------------------------

Select the **Constant** button for a list of constant values and names.

### Syntax

object.**AzimuthDefinitionMode**

### Elements

**object**

Required. The **ProjSpace** object.

### DataType

Read-Write Constant

### Remarks

Depending on the currently assigned projection algorithm, changing the
**AzimuthDefinitionMode** property value may change additional property
values.

For the Local Space Rectangular and Oblique Mercator projection
algorithms the **AzimuthDefinitionMode** property is read-write and the
valid values are *csadmDirect* and *csadmByTwoPoints*.

For the Laborde, Rectified Skew Orthomorphic, Hungarian EOV and Oblique
Cylindric, and Switzerland LV projection algorithms the
**AzimuthDefinitionMode** property is preset to *csadmDirect* and is
read-only.

For each of the two State Plane Coordinate System projections this
property is available in the single case of the Alaska 1 zone, where the
underlying projection algorithm is Oblique Mercator, the azimuth
definition mode is *csadmDirect*, and the property is read-only.

The [**ProjAlgorithmVal**](CS_ProjAlgorithmVal_Property.htm) or
[**ProjAlgorithmStr**](CS_ProjAlgorithmStr_Property.htm) property
automatically sets the **AzimuthDefinitionMode** property to a
predefined default value when the algorithm is set to a value for which
azimuth definition mode is a valid parameter. Therefore, resetting
either of these projection algorithm properties after changing the
**AzimuthDefinitionMode** property value resets the
**AzimuthDefinitionMode** property to its predefined default value.
