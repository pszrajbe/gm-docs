# DatumTransformation

The[ DatumTransformation]{style="font-weight: bold;"} object defines a
horizontal geodetic datum transformation model and defines its
parameters for the transformation of coordinates between different
horizontal geodetic datums.

[Typelib:]{style="font-weight: bold;"} CCSCSServices   [ProgID:
]{style="font-weight: bold;"}n/a

+--------------------------------------+-------------------------+-----+
| Properties:                          |                         |     |
+--------------------------------------+-------------------------+-----+
| BursaWolf                            | BursaWolf               | r   |
+--------------------------------------+-------------------------+-----+
| ComplexPolynomial                    | ComplexPolynomial       | r   |
+--------------------------------------+-------------------------+-----+
| DatumTransModelTypeStrings           | StringCollection        | r   |
+--------------------------------------+-------------------------+-----+
| Description                          | String                  | r/w |
+--------------------------------------+-------------------------+-----+
| Direction                            | Constant                | r/w |
+--------------------------------------+-------------------------+-----+
| ForwardInputSpaceGeodeticDatumStr    | String                  | r/w |
+--------------------------------------+-------------------------+-----+
| ForwardInputSpaceGeodeticDatumVal    | Constant                | r/w |
+--------------------------------------+-------------------------+-----+
| ForwardInputSpaceVerticalDatumStr    | String                  | r/w |
+--------------------------------------+-------------------------+-----+
| ForwardInputSpaceVerticalDatumVal    | Constant                | r/w |
+--------------------------------------+-------------------------+-----+
| ForwardOutputSpaceGeodeticDatumStr   | String                  | r/w |
+--------------------------------------+-------------------------+-----+
| ForwardOutputSpaceGeodeticDatumVal   | Constant                | r/w |
+--------------------------------------+-------------------------+-----+
| ForwardOutputSpaceVerticalDatumStr   | String                  | r/w |
+--------------------------------------+-------------------------+-----+
| ForwardOutputSpaceVerticalDatumVal   | Constant                | r/w |
+--------------------------------------+-------------------------+-----+
| GeodeticDatumStrings                 | StringCollection        | r   |
+--------------------------------------+-------------------------+-----+
| ModelTypeStr                         | String                  | r/w |
+--------------------------------------+-------------------------+-----+
| ModelTypeVal                         | Constant                | r/w |
+--------------------------------------+-------------------------+-----+
| MultipleRegression                   | MultipleRegression      | r   |
+--------------------------------------+-------------------------+-----+
| Name                                 | String                  | r/w |
+--------------------------------------+-------------------------+-----+
| SecondDegreePolynomial               | SecondDegreePolynomial  | r   |
+--------------------------------------+-------------------------+-----+
| StandardMolodensky                   | StandardMolodensky      | r   |
+--------------------------------------+-------------------------+-----+
| UserSuppliedConfigurationParameters  | String                  | r/w |
+--------------------------------------+-------------------------+-----+
| VerticalDatumStrings                 | DGMStringCollection     | r   |
+--------------------------------------+-------------------------+-----+

 

+-----------------------------------+-----------------------------------+
| Methods:                          |                                   |
+-----------------------------------+-----------------------------------+
| CopyTo                            | \[in\] IDispatch                  |
|                                   | DatumTransformationDest           |
+-----------------------------------+-----------------------------------+
| IsTransformationValid             | \[in\] Constant InputPointType,\  |
|                                   | \[in\] Integer InputSpaceID,\     |
|                                   | \[in\] Constant OutputPointType,\ |
|                                   | \[in\] Integer OutputSpaceID,\    |
|                                   | out Boolean lpIsValid             |
+-----------------------------------+-----------------------------------+
| TransformPoint                    | \[in\] Constant InputPointType,\  |
|                                   | \[in\] Integer InputSpaceID,\     |
|                                   | \[in\] Constant OutputPointType,\ |
|                                   | \[in\] Integer OutputSpaceID,\    |
|                                   | \[out\] Double lpX,\              |
|                                   | \[out\] Double lpY,\              |
|                                   | \[out\] Double lpZ                |
+-----------------------------------+-----------------------------------+
| TransformPoints                   | \[in\] Constant InputPointType,\  |
|                                   | \[in\] Integer InputSpaceID,\     |
|                                   | \[in\] Constant OutputPointType,\ |
|                                   | \[in\] Integer OutputSpaceID,\    |
|                                   | \[in\] Integer Count,\            |
|                                   | \[in\] Double lpPoints            |
+-----------------------------------+-----------------------------------+
