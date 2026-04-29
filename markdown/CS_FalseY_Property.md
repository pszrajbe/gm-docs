# FalseY Property

### Description

The **FalseY** property uses a double precision value (in meters) to set
or get the false Y projection parameter. The false Y projection
parameter specifies the Y coordinate value that is assigned to the
origin of the projection, with the following exceptions: For the
Laborde, preset Hungarian (EOV and Oblique Cylindric), and preset
Switzerland LV projections the FalseY value applies to the map center.
For the Oblique Mercator and Rectified Skew Orthomorphic projection
algorithms the false Y value applies to the skew origin. For each of the
two State Plane Coordinate System projections in the single case of the
Alaska 1 zone the false Y value applies to the skew origin.

------------------------------------------------------------------------

**Note:** Some projection algorithms may not accept a change in the
property value (the value is preset). In this case, the property ignores
the newly assigned value and retains the preset value.

------------------------------------------------------------------------

### Syntax

object.**FalseY**

### Elements

**object**

Required. The **ProjSpace** object.

### DataType

Read-write Double

### Remarks

The [**ProjAlgorithmVal**](CS_ProjAlgorithmVal_Property.htm) or
[**ProjAlgorithmStr**](CS_ProjAlgorithmStr_Property.htm) property
automatically sets the **FalseY** property to a predefined default
value. Therefore, resetting either of these projection algorithm
properties after changing the **FalseY** property value resets the
**FalseY** property to its predefined default value.

The zoned projections (ARC, Gauss-Boaga, Gauss Conformal, Gauss-Kruger,
HR_HDKS, Japan Plane Rectangular, KKJ, RT 90, SPCS, SWEREF 99, UPS, UTM)
set the **FalseY** property to a value specific to the chosen zone. The
Bipolar Oblique Conic Conformal, British National Grid, Budapest
Stereographic, EOV, Hungarian Oblique Cylindric, Krovak, MK_TM, New
Brunswick Stereographic, New Zealand Map Grid, New Zealand Transverse
Mercator, RD (Amersfoort), SI_TM, Spherical Mercator for Visualization,
and Switzerland LV projections also preset the **FalseY** property. For
these zoned and preset projections the **FalseY** property is read-only.
