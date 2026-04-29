# CSAzimuthDefinitionMode Constants

### Description

The **CSAzimuthDefinitionModeConstants** enumeration is used with the
**ProjSpace.AzimuthDefinitionMode** property as the list of options
available for specifying how the azimuth angle projection parameter is
defined.

  ------------------------ ----------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  **Constant**             **Value**   **Meaning**
  ***csadmDirect***        0           Azimuth value (at specified location for projection) may be set or retrieved directly.
  ***csadmByTwoPoints***   1           Azimuth value (at specified location for projection) is defined by providing the coordinates of two points. For Oblique Mercator the longitude and latitude of two points along the central line are used. For Local Space Rectangular the longitude, latitude, and geometric height of two points are used. For both projections neither point is required to coincide with the location at which the azimuth angle is measured.
  ------------------------ ----------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
