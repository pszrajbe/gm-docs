# CSSReferenceSpace Constants

### Description

The **CSSReferenceSpaceConstants** enumeration is used with the
**MeasurementService.ReferenceSpace** property as the list of options
available for specifying the reference space with regard to which
measurements are made. This option may be stored in the
**UnitAndFormatSpec.MeasurementReferenceSpace** property.

  ----------------------- ----------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  **Constant**            **Value**   **Meaning**
  ***gmcssGeographic***   0           Measurements are computed on the surface of the ellipsoid (taking the earth\'s curvature into account). Two-dimensional distances are also referred to as geodesic distances; three-dimensional distances are also referred to as geocentric chord distances.
  ***gmcssProjection***   1           Measurements are computed on the projection plane. These measurements are affected by projection distortions.
  ***gmcssPaper***        2           Measurements are computed on the paper plane (scaled from the projection plane).
  ----------------------- ----------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
