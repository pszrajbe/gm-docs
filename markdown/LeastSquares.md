# LeastSquares

[LeastSquares]{style="font-weight: bold;"}

[Typelib:]{style="font-weight: bold;"} CCSCSServices   [ProgID:
]{style="font-weight: bold;"}n/a

+----------------------------------+-----------------------------+-----+
| Properties:                      |                             |     |
+----------------------------------+-----------------------------+-----+
| AdjObservationCovarianceMatrix   | Variant                     | r   |
+----------------------------------+-----------------------------+-----+
| ApplyResidualSmoothing           | Boolean                     | r/w |
+----------------------------------+-----------------------------+-----+
| ConstraintsUsage                 | Boolean                     | r/w |
+----------------------------------+-----------------------------+-----+
| Degree                           | Integer                     | r/w |
+----------------------------------+-----------------------------+-----+
| DegreesOfFreedom                 | Integer                     | r   |
+----------------------------------+-----------------------------+-----+
| Description                      | String                      | r/w |
+----------------------------------+-----------------------------+-----+
| HomogeneousParameterMatrix       | Variant                     | r   |
+----------------------------------+-----------------------------+-----+
| HomogeneousParamMatrixType       | Constant                    | r/w |
+----------------------------------+-----------------------------+-----+
| InputPointType                   | CSPointConstant             | r/w |
+----------------------------------+-----------------------------+-----+
| InputSpaceID                     | Integer                     | r/w |
+----------------------------------+-----------------------------+-----+
| Is3d                             | Boolean                     | r   |
+----------------------------------+-----------------------------+-----+
| IsLinear                         | Boolean                     | r   |
+----------------------------------+-----------------------------+-----+
| LeastSquaresModelTypeStrings     | DGMStringCollection         | r   |
+----------------------------------+-----------------------------+-----+
| ModelTypeStr                     | String                      | r/w |
+----------------------------------+-----------------------------+-----+
| ModelTypeVal                     | Constant                    | r/w |
+----------------------------------+-----------------------------+-----+
| Name                             | String                      | r/w |
+----------------------------------+-----------------------------+-----+
| NumberControlPointsNeeded        | Integer                     | r   |
+----------------------------------+-----------------------------+-----+
| NumberTransformationParameters   | Integer                     | r   |
+----------------------------------+-----------------------------+-----+
| ObservationMatrixSize            | Integer                     | r   |
+----------------------------------+-----------------------------+-----+
| Observations                     | DGMObservations             | r   |
+----------------------------------+-----------------------------+-----+
| OutputPointType                  | CSPointConstant             | r/w |
+----------------------------------+-----------------------------+-----+
| OutputSpaceID                    | Integer                     | r/w |
+----------------------------------+-----------------------------+-----+
| ParameterCovarianceMatrix        | Variant                     | r   |
+----------------------------------+-----------------------------+-----+
| ResidualCovarianceMatrix         | Variant                     | r   |
+----------------------------------+-----------------------------+-----+
| ResidualSmoothingExponent        | Double                      | r/w |
+----------------------------------+-----------------------------+-----+
| RootMeanSquareOfResiduals        | Double                      | r   |
+----------------------------------+-----------------------------+-----+
| SingleParameterConstraints       | SingleParameterConstraints  | r   |
+----------------------------------+-----------------------------+-----+
| TransformationParameters         | Variant                     | r   |
+----------------------------------+-----------------------------+-----+
| VarianceFactor                   | Double                      | r   |
+----------------------------------+-----------------------------+-----+
| WeightsUsage                     | Constant                    | r/w |
+----------------------------------+-----------------------------+-----+

 

+--------------------------+-------------------------------------------+
| Methods:                 |                                           |
+--------------------------+-------------------------------------------+
| CalculateTransformation  |                                           |
+--------------------------+-------------------------------------------+
| CopyTo                   | \[in\] DGMLeastSquares LeastSquaresDest   |
+--------------------------+-------------------------------------------+
| IsTransformationValid    | \[in\] CSPointConstants InputPointType,\  |
|                          | \[in\] long InputSpaceID,\                |
|                          | \[in\] CSPointConstants OutputPointType,\ |
|                          | \[in\] long OutputSpaceID,\               |
|                          | \[out\] Boolean IsValid                   |
+--------------------------+-------------------------------------------+
| TransformPoint           | \[in\] CSPointConstants InputPointType,\  |
|                          | \[in\] Integer InputSpaceID,\             |
|                          | \[in\] CSPointConstants OutputPointType,\ |
|                          | \[in\] Integer OutputSpaceID,\            |
|                          | \[out\] Double X,\                        |
|                          | \[out\] Double Y,\                        |
|                          | \[out\] Double Z                          |
+--------------------------+-------------------------------------------+
| TransformPoints          | \[in\] CSPointConstantsInputPointType,\   |
|                          | \[in\] Integer InputSpaceID,\             |
|                          | \[in\] CSPointConstants OutputPointType,\ |
|                          | \[in\] Integer OutputSpaceID,\            |
|                          | \[in\] Integer Count,\                    |
|                          | \[in,out\] Double Points                  |
+--------------------------+-------------------------------------------+
