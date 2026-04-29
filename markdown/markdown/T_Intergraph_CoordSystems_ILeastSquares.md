::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::::: {#TopicContent .topicContent}
+-----------------------------------------------------------------------+
| # ILeastSquares Interface                                             |
+-----------------------------------------------------------------------+

[]{.introStyle}

::: summary
The [ILeastSquares]{.selflink} interface uses least squares mathematics
to perform control-point-based registration between two sets of
coordinate points. This operation derives a transformation that may be
used to transform points between the two reference spaces defined by the
two sets of control points. This transformation may be considered to
represent the \"best\" set of parameters for a given functional
relationship between the two reference spaces.
:::

**Namespace:**
 [Intergraph.CoordSystems](N_Intergraph_CoordSystems.htm)\
**Assembly:**  Intergraph.CoordSystems (in Intergraph.CoordSystems.dll)
Version: 16.8

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID1RBToggle
.collapseToggle}Syntax]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID1RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID1RB', event)"
tabindex="0"}
:::

:::::::::::::::: {#ID1RBSection .collapsibleSection}
::::::::::::::: codeSnippetContainer
::::::: codeSnippetContainerTabs
::: {#ID0EDCA_tab1 .codeSnippetContainerTab}
[C#](#){onclick="javascript:ChangeTab('ID0EDCA','cs','1','4');return false;"}
:::

::: {#ID0EDCA_tab2 .codeSnippetContainerTab}
[VB](#){onclick="javascript:ChangeTab('ID0EDCA','vb','2','4');return false;"}
:::

::: {#ID0EDCA_tab3 .codeSnippetContainerTab}
[C++](#){onclick="javascript:ChangeTab('ID0EDCA','cpp','3','4');return false;"}
:::

::: {#ID0EDCA_tab4 .codeSnippetContainerTab}
[F#](#){onclick="javascript:ChangeTab('ID0EDCA','fs','4','4');return false;"}
:::
:::::::

::::::::: codeSnippetContainerCodeContainer
:::: codeSnippetToolBar
::: codeSnippetToolBarText
[Copy](# "Copy"){#ID0EDCA_copyCode .copyCodeSnippet
onclick="javascript:CopyToClipboard('ID0EDCA');return false;"}
:::
::::

::: {#ID0EDCA_code_Div1 .codeSnippetContainerCode style="display: block"}
``` {xml:space="preserve"}
public interface ILeastSquares
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Public Interface ILeastSquares
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
public interface class ILeastSquares
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
type ILeastSquares =  interface end
```
:::
:::::::::
:::::::::::::::
::::::::::::::::

The [ILeastSquares]{.selflink} type exposes the following members.

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Properties]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
+-------------------------------------------------------+----------------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------+
|                                                       | Name                                                                                                           | Description                                                                                                     |
+=======================================================+================================================================================================================+=================================================================================================================+
| ![Public                                              | [AdjObservationCovarianceMatrix](P_Intergraph_CoordSystems_ILeastSquares_AdjObservationCovarianceMatrix.htm)   | ::: summary                                                                                                     |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                | Returns a covariance matrix of the adjusted control point observations. This is a square matrix of dimension    |
|                                                       |                                                                                                                | [ObservationMatrixSize](P_Intergraph_CoordSystems_ILeastSquares_ObservationMatrixSize.htm) by                   |
|                                                       |                                                                                                                | [ObservationMatrixSize](P_Intergraph_CoordSystems_ILeastSquares_ObservationMatrixSize.htm). The matrix is       |
|                                                       |                                                                                                                | returned as a one-dimensional array of doubles, where the matrix is laid out in row-major order.                |
|                                                       |                                                                                                                | :::                                                                                                             |
+-------------------------------------------------------+----------------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------+
| ![Public                                              | [ApplyResidualSmoothing](P_Intergraph_CoordSystems_ILeastSquares_ApplyResidualSmoothing.htm)                   | ::: summary                                                                                                     |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                | Sets or returns the option controlling whether or not the residual smoothing technique is applied during point  |
|                                                       |                                                                                                                | transformations (during calls to the [TransformPoint(CSPointConstants, Int32, CSPointConstants, Int32,          |
|                                                       |                                                                                                                | Double[]{#LSTE77D5E38_0}](M_Intergraph_CoordSystems_ILinkableTransformation_TransformPoint.htm)                 |
|                                                       |                                                                                                                |                                                                                                                 |
|                                                       |                                                                                                                | , Double[]{#LSTE77D5E38_1}                                                                                      |
|                                                       |                                                                                                                |                                                                                                                 |
|                                                       |                                                                                                                | , Double[]{#LSTE77D5E38_2}                                                                                      |
|                                                       |                                                                                                                |                                                                                                                 |
|                                                       |                                                                                                                | ) and [TransformPoints(CSPointConstants, Int32, CSPointConstants, Int32,                                        |
|                                                       |                                                                                                                | []{#LSTE77D5E38_3}](M_Intergraph_CoordSystems_ILinkableTransformation_TransformPoints.htm)                      |
|                                                       |                                                                                                                |                                                                                                                 |
|                                                       |                                                                                                                | Double[]{#LSTE77D5E38_4}                                                                                        |
|                                                       |                                                                                                                |                                                                                                                 |
|                                                       |                                                                                                                | []{#LSTE77D5E38_5}                                                                                              |
|                                                       |                                                                                                                |                                                                                                                 |
|                                                       |                                                                                                                | ) methods).                                                                                                     |
|                                                       |                                                                                                                | :::                                                                                                             |
+-------------------------------------------------------+----------------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------+
| ![Public                                              | [CheckPointCount](P_Intergraph_CoordSystems_ILeastSquares_CheckPointCount.htm)                                 | ::: summary                                                                                                     |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                | Returns the number of [Observations](P_Intergraph_CoordSystems_ILeastSquares_Observations.htm) that are check   |
|                                                       |                                                                                                                | points.                                                                                                         |
|                                                       |                                                                                                                | :::                                                                                                             |
+-------------------------------------------------------+----------------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------+
| ![Public                                              | [ConstraintsUsage](P_Intergraph_CoordSystems_ILeastSquares_ConstraintsUsage.htm)                               | ::: summary                                                                                                     |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                | Sets or returns the option controlling whether or not the calculation of the transformation constrains the      |
|                                                       |                                                                                                                | transformation solution using the contents of the                                                               |
|                                                       |                                                                                                                | [SingleParamConstraintDictionary](P_Intergraph_CoordSystems_ILeastSquares_SingleParamConstraintDictionary.htm). |
|                                                       |                                                                                                                | :::                                                                                                             |
+-------------------------------------------------------+----------------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------+
| ![Public                                              | [ControlPointCount](P_Intergraph_CoordSystems_ILeastSquares_ControlPointCount.htm)                             | ::: summary                                                                                                     |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                | Returns the number of [Observations](P_Intergraph_CoordSystems_ILeastSquares_Observations.htm) that are control |
|                                                       |                                                                                                                | points.                                                                                                         |
|                                                       |                                                                                                                | :::                                                                                                             |
+-------------------------------------------------------+----------------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------+
| ![Public                                              | [Degree](P_Intergraph_CoordSystems_ILeastSquares_Degree.htm)                                                   | ::: summary                                                                                                     |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                | Sets or returns the degree of the polynomial used when the model type has been set to one of the polynomial     |
|                                                       |                                                                                                                | models.                                                                                                         |
|                                                       |                                                                                                                | :::                                                                                                             |
+-------------------------------------------------------+----------------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------+
| ![Public                                              | [DegreesOfFreedom](P_Intergraph_CoordSystems_ILeastSquares_DegreesOfFreedom.htm)                               | ::: summary                                                                                                     |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                | Returns a statistic regarding the calculated transformation that is a measure of the redundancy of the          |
|                                                       |                                                                                                                | transformation solution. For a transformation that is not rank-deficient, the **DegreesOfFreedom** may be       |
|                                                       |                                                                                                                | defined as the dimension of the model (2 or 3) multiplied by the difference between the number of control       |
|                                                       |                                                                                                                | points used and the minimum number of control points required by the model. For a rank-deficient                |
|                                                       |                                                                                                                | transformation, the **DegreesOfFreedom** is modified by the amount of the deficiency.                           |
|                                                       |                                                                                                                | :::                                                                                                             |
+-------------------------------------------------------+----------------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------+
| ![Public                                              | [Description](P_Intergraph_CoordSystems_ILeastSquares_Description.htm)                                         | ::: summary                                                                                                     |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                | Sets or returns an information string that can be used to hold additional information for a particular least    |
|                                                       |                                                                                                                | squares transformation object with its unique parameters (the particular instance of the class whose            |
|                                                       |                                                                                                                | implementation of this interface has been called).                                                              |
|                                                       |                                                                                                                | :::                                                                                                             |
+-------------------------------------------------------+----------------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------+
| ![Public                                              | [HomogeneousParameterMatrix](P_Intergraph_CoordSystems_ILeastSquares_HomogeneousParameterMatrix.htm)           | ::: summary                                                                                                     |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                | Returns the transformation in the form of a 4 x 4 matrix. The matrix is returned as a one-dimensional array of  |
|                                                       |                                                                                                                | 16 doubles, where the matrix is laid out in row-major order. For some models (see remarks), the transformation  |
|                                                       |                                                                                                                | can only be approximated in this 4 x 4 matrix.                                                                  |
|                                                       |                                                                                                                | :::                                                                                                             |
+-------------------------------------------------------+----------------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------+
| ![Public                                              | [HomogeneousParamMatrixType](P_Intergraph_CoordSystems_ILeastSquares_HomogeneousParamMatrixType.htm)           | ::: summary                                                                                                     |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                | Sets or returns the option controlling whether the                                                              |
|                                                       |                                                                                                                | [HomogeneousParameterMatrix](P_Intergraph_CoordSystems_ILeastSquares_HomogeneousParameterMatrix.htm) property   |
|                                                       |                                                                                                                | is defined for a right-handed or left-handed system.                                                            |
|                                                       |                                                                                                                | :::                                                                                                             |
+-------------------------------------------------------+----------------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------+
| ![Public                                              | [InputPointType](P_Intergraph_CoordSystems_ILeastSquares_InputPointType.htm)                                   | ::: summary                                                                                                     |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                | Sets or returns the point type of points on input when they are being transformed from the reference space of   |
|                                                       |                                                                                                                | System 1 to the reference space of System 2.                                                                    |
|                                                       |                                                                                                                | :::                                                                                                             |
+-------------------------------------------------------+----------------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------+
| ![Public                                              | [InputSpaceID](P_Intergraph_CoordSystems_ILeastSquares_InputSpaceID.htm)                                       | ::: summary                                                                                                     |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                | Sets or returns the reference space identifier of points on input when they are being transformed from the      |
|                                                       |                                                                                                                | reference space of System 1 to the reference space of System 2.                                                 |
|                                                       |                                                                                                                | :::                                                                                                             |
+-------------------------------------------------------+----------------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------+
| ![Public                                              | [Is3d](P_Intergraph_CoordSystems_ILeastSquares_Is3d.htm)                                                       | ::: summary                                                                                                     |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                | Returns a boolean value that indicates whether or not the chosen [ILeastSquares]{.selflink} model type is       |
|                                                       |                                                                                                                | three-dimensional.                                                                                              |
|                                                       |                                                                                                                | :::                                                                                                             |
+-------------------------------------------------------+----------------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------+
| ![Public                                              | [IsLinear](P_Intergraph_CoordSystems_ILeastSquares_IsLinear.htm)                                               | ::: summary                                                                                                     |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                | Returns a boolean value that indicates whether or not the chosen [ILeastSquares]{.selflink} model type is       |
|                                                       |                                                                                                                | linear.                                                                                                         |
|                                                       |                                                                                                                | :::                                                                                                             |
+-------------------------------------------------------+----------------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------+
| ![Public                                              | [LeastSquaresModelTypeStrings](P_Intergraph_CoordSystems_ILeastSquares_LeastSquaresModelTypeStrings.htm)       | ::: summary                                                                                                     |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                | Returns a string collection that enumerates the list of names of the available least squares model types. This  |
|                                                       |                                                                                                                | enumeration is the set of possible values for the                                                               |
|                                                       |                                                                                                                | [ModelTypeString](P_Intergraph_CoordSystems_ILeastSquares_ModelTypeString.htm) property.                        |
|                                                       |                                                                                                                | :::                                                                                                             |
+-------------------------------------------------------+----------------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------+
| ![Public                                              | [ModelTypeString](P_Intergraph_CoordSystems_ILeastSquares_ModelTypeString.htm)                                 | ::: summary                                                                                                     |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                | Sets or returns the least squares model type using a character string from a standard list of least squares     |
|                                                       |                                                                                                                | model type names.                                                                                               |
|                                                       |                                                                                                                | :::                                                                                                             |
+-------------------------------------------------------+----------------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------+
| ![Public                                              | [ModelTypeValue](P_Intergraph_CoordSystems_ILeastSquares_ModelTypeValue.htm)                                   | ::: summary                                                                                                     |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                | Sets or returns the least squares model type using a predefined model constant.                                 |
|                                                       |                                                                                                                | :::                                                                                                             |
+-------------------------------------------------------+----------------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------+
| ![Public                                              | [Name](P_Intergraph_CoordSystems_ILeastSquares_Name.htm)                                                       | ::: summary                                                                                                     |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                | Sets or returns an information string that can be used to hold a name for a particular least squares            |
|                                                       |                                                                                                                | transformation object with its unique parameters (the particular instance of the class whose implementation of  |
|                                                       |                                                                                                                | this interface has been called).                                                                                |
|                                                       |                                                                                                                | :::                                                                                                             |
+-------------------------------------------------------+----------------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------+
| ![Public                                              | [NumberControlPointsNeeded](P_Intergraph_CoordSystems_ILeastSquares_NumberControlPointsNeeded.htm)             | ::: summary                                                                                                     |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                | Returns the minimum number of control points that must be defined in order to calculate the transformation,     |
|                                                       |                                                                                                                | given current property settings.                                                                                |
|                                                       |                                                                                                                | :::                                                                                                             |
+-------------------------------------------------------+----------------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------+
| ![Public                                              | [NumberTransformationParameters](P_Intergraph_CoordSystems_ILeastSquares_NumberTransformationParameters.htm)   | ::: summary                                                                                                     |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                | Returns the number of parameters in the transformation, given current property settings. This number is         |
|                                                       |                                                                                                                | provided regardless of whether or not the transformation has actually been calculated.                          |
|                                                       |                                                                                                                | :::                                                                                                             |
+-------------------------------------------------------+----------------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------+
| ![Public                                              | [ObservationMatrixSize](P_Intergraph_CoordSystems_ILeastSquares_ObservationMatrixSize.htm)                     | ::: summary                                                                                                     |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                | Returns the number which is both the row and column size for the covariance statistics matrices which are       |
|                                                       |                                                                                                                | related to observation data. This number is based upon current property settings and is provided regardless of  |
|                                                       |                                                                                                                | whether or not the transformation has actually been calculated.                                                 |
|                                                       |                                                                                                                | :::                                                                                                             |
+-------------------------------------------------------+----------------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------+
| ![Public                                              | [Observations](P_Intergraph_CoordSystems_ILeastSquares_Observations.htm)                                       | ::: summary                                                                                                     |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                | Returns the list of [IObservation](T_Intergraph_CoordSystems_IObservation.htm) interfaces for the observations. |
|                                                       |                                                                                                                | Each [IObservation](T_Intergraph_CoordSystems_IObservation.htm) interface provides access to a control or check |
|                                                       |                                                                                                                | point pair and statistics that are kept per-observation.                                                        |
|                                                       |                                                                                                                | :::                                                                                                             |
+-------------------------------------------------------+----------------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------+
| ![Public                                              | [OutputPointType](P_Intergraph_CoordSystems_ILeastSquares_OutputPointType.htm)                                 | ::: summary                                                                                                     |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                | Sets or returns the point type of points on output when they are being transformed from the reference space of  |
|                                                       |                                                                                                                | System 1 to the reference space of System 2.                                                                    |
|                                                       |                                                                                                                | :::                                                                                                             |
+-------------------------------------------------------+----------------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------+
| ![Public                                              | [OutputSpaceID](P_Intergraph_CoordSystems_ILeastSquares_OutputSpaceID.htm)                                     | ::: summary                                                                                                     |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                | Sets or returns the reference space identifier of points on output when they are being transformed from the     |
|                                                       |                                                                                                                | reference space of System 1 to the reference space of System 2.                                                 |
|                                                       |                                                                                                                | :::                                                                                                             |
+-------------------------------------------------------+----------------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------+
| ![Public                                              | [ParameterCovarianceMatrix](P_Intergraph_CoordSystems_ILeastSquares_ParameterCovarianceMatrix.htm)             | ::: summary                                                                                                     |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                | Returns a covariance matrix of the transformation parameters. This is a square matrix of dimension              |
|                                                       |                                                                                                                | [NumberTransformationParameters](P_Intergraph_CoordSystems_ILeastSquares_NumberTransformationParameters.htm) by |
|                                                       |                                                                                                                | [NumberTransformationParameters](P_Intergraph_CoordSystems_ILeastSquares_NumberTransformationParameters.htm).   |
|                                                       |                                                                                                                | The matrix is returned as a one-dimensional array of doubles, where the matrix is laid out in row-major order.  |
|                                                       |                                                                                                                | :::                                                                                                             |
+-------------------------------------------------------+----------------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------+
| ![Public                                              | [ResidualCovarianceMatrix](P_Intergraph_CoordSystems_ILeastSquares_ResidualCovarianceMatrix.htm)               | ::: summary                                                                                                     |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                | Returns a covariance matrix of the residuals for control-point observations. This is a square matrix of         |
|                                                       |                                                                                                                | dimension [ObservationMatrixSize](P_Intergraph_CoordSystems_ILeastSquares_ObservationMatrixSize.htm) by         |
|                                                       |                                                                                                                | [ObservationMatrixSize](P_Intergraph_CoordSystems_ILeastSquares_ObservationMatrixSize.htm). The matrix is       |
|                                                       |                                                                                                                | returned as a one-dimensional array of doubles, where the matrix is laid out in row-major order.                |
|                                                       |                                                                                                                | :::                                                                                                             |
+-------------------------------------------------------+----------------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------+
| ![Public                                              | [ResidualSmoothingExponent](P_Intergraph_CoordSystems_ILeastSquares_ResidualSmoothingExponent.htm)             | ::: summary                                                                                                     |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                | Sets or returns the exponent used in the residual smoothing algorithm that may optionally be applied during     |
|                                                       |                                                                                                                | point transformations (during calls to the [TransformPoint(CSPointConstants, Int32, CSPointConstants, Int32,    |
|                                                       |                                                                                                                | Double[]{#LSTE77D5E38_6}](M_Intergraph_CoordSystems_ILinkableTransformation_TransformPoint.htm)                 |
|                                                       |                                                                                                                |                                                                                                                 |
|                                                       |                                                                                                                | , Double[]{#LSTE77D5E38_7}                                                                                      |
|                                                       |                                                                                                                |                                                                                                                 |
|                                                       |                                                                                                                | , Double[]{#LSTE77D5E38_8}                                                                                      |
|                                                       |                                                                                                                |                                                                                                                 |
|                                                       |                                                                                                                | ) and [TransformPoints(CSPointConstants, Int32, CSPointConstants, Int32,                                        |
|                                                       |                                                                                                                | []{#LSTE77D5E38_9}](M_Intergraph_CoordSystems_ILinkableTransformation_TransformPoints.htm)                      |
|                                                       |                                                                                                                |                                                                                                                 |
|                                                       |                                                                                                                | Double[]{#LSTE77D5E38_10}                                                                                       |
|                                                       |                                                                                                                |                                                                                                                 |
|                                                       |                                                                                                                | []{#LSTE77D5E38_11}                                                                                             |
|                                                       |                                                                                                                |                                                                                                                 |
|                                                       |                                                                                                                | ) methods).                                                                                                     |
|                                                       |                                                                                                                | :::                                                                                                             |
+-------------------------------------------------------+----------------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------+
| ![Public                                              | [RootMeanSquareOfResiduals](P_Intergraph_CoordSystems_ILeastSquares_RootMeanSquareOfResiduals.htm)             | ::: summary                                                                                                     |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                | Returns the root mean square of the residuals for the control points used to calculate the transformation. This |
|                                                       |                                                                                                                | is the square root of the sum of the residuals squared divided by the number of control points. For             |
|                                                       |                                                                                                                | two-dimensional models, residuals in X and Y are used. For three-dimensional models, residuals in X, Y, and Z   |
|                                                       |                                                                                                                | are used. For linear models, residuals only exist for system 2. For nonlinear models, residuals from both       |
|                                                       |                                                                                                                | system 1 and system 2 are used.                                                                                 |
|                                                       |                                                                                                                | :::                                                                                                             |
+-------------------------------------------------------+----------------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------+
| ![Public                                              | [SingleParamConstraintDictionary](P_Intergraph_CoordSystems_ILeastSquares_SingleParamConstraintDictionary.htm) | ::: summary                                                                                                     |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                | Returns the dictionary of single parameter constraints. Each dictionary entry specifies a constraint upon a     |
|                                                       |                                                                                                                | particular parameter of the calculated transformation (a particular element of the                              |
|                                                       |                                                                                                                | [TransformationParameters](P_Intergraph_CoordSystems_ILeastSquares_TransformationParameters.htm) array).        |
|                                                       |                                                                                                                | :::                                                                                                             |
+-------------------------------------------------------+----------------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------+
| ![Public                                              | [TransformationParameters](P_Intergraph_CoordSystems_ILeastSquares_TransformationParameters.htm)               | ::: summary                                                                                                     |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                | Returns the parameters of the calculated transformation. The parameters are returned as a one-dimensional array |
|                                                       |                                                                                                                | of doubles of size                                                                                              |
|                                                       |                                                                                                                | [NumberTransformationParameters](P_Intergraph_CoordSystems_ILeastSquares_NumberTransformationParameters.htm).   |
|                                                       |                                                                                                                | :::                                                                                                             |
+-------------------------------------------------------+----------------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------+
| ![Public                                              | [VarianceFactor](P_Intergraph_CoordSystems_ILeastSquares_VarianceFactor.htm)                                   | ::: summary                                                                                                     |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                | Returns the variance factor statistic, which is a single number giving a measure of the overall accuracy of the |
|                                                       |                                                                                                                | adjusted data. The variance factor is the sum of the weighted residuals squared (for all control points)        |
|                                                       |                                                                                                                | divided by the degrees of freedom.                                                                              |
|                                                       |                                                                                                                | :::                                                                                                             |
+-------------------------------------------------------+----------------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------+
| ![Public                                              | [WeightsUsage](P_Intergraph_CoordSystems_ILeastSquares_WeightsUsage.htm)                                       | ::: summary                                                                                                     |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                | Sets or returns the option controlling how the standard deviation values for control point observations are     |
|                                                       |                                                                                                                | used as weights in the calculation of the transformation.                                                       |
|                                                       |                                                                                                                | :::                                                                                                             |
+-------------------------------------------------------+----------------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------+

[Top](#PageHeader)
:::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID3RBToggle
.collapseToggle}Methods]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID3RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID3RB', event)"
tabindex="0"}
:::

::: {#ID3RBSection .collapsibleSection}
+-------------------------------------------------+------------------------------------------------------------------------------------------------+---------------------------------------------------------------------------+
|                                                 | Name                                                                                           | Description                                                               |
+=================================================+================================================================================================+===========================================================================+
| ![Public                                        | [CalculateTransformation](M_Intergraph_CoordSystems_ILeastSquares_CalculateTransformation.htm) | ::: summary                                                               |
| method](../icons/pubmethod.gif "Public method") |                                                                                                | Validates the current configuration and then applies least squares        |
|                                                 |                                                                                                | mathematics as specified to produce a transformation between system 1 and |
|                                                 |                                                                                                | system 2, using the control-point type                                    |
|                                                 |                                                                                                | [Observations](P_Intergraph_CoordSystems_ILeastSquares_Observations.htm). |
|                                                 |                                                                                                | Statistics regarding the transformation are also calculated.              |
|                                                 |                                                                                                | :::                                                                       |
+-------------------------------------------------+------------------------------------------------------------------------------------------------+---------------------------------------------------------------------------+
| ![Public                                        | [CreateObservation](M_Intergraph_CoordSystems_ILeastSquares_CreateObservation.htm)             | ::: summary                                                               |
| method](../icons/pubmethod.gif "Public method") |                                                                                                | Creates a new observation within the                                      |
|                                                 |                                                                                                | [Observations](P_Intergraph_CoordSystems_ILeastSquares_Observations.htm)  |
|                                                 |                                                                                                | list and returns its                                                      |
|                                                 |                                                                                                | [IObservation](T_Intergraph_CoordSystems_IObservation.htm) interface to   |
|                                                 |                                                                                                | the caller.                                                               |
|                                                 |                                                                                                | :::                                                                       |
+-------------------------------------------------+------------------------------------------------------------------------------------------------+---------------------------------------------------------------------------+

[Top](#PageHeader)
:::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID4RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID4RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID4RB', event)"
tabindex="0"}
:::

::: {#ID4RBSection .collapsibleSection}
The [ILeastSquares]{.selflink} interface also makes available certain
statistics derived from the transformation that it produces. Other
statistics are available from the
[ILinearModelResidual](T_Intergraph_CoordSystems_ILinearModelResidual.htm)
and
[INonlinearModelResidual](T_Intergraph_CoordSystems_INonlinearModelResidual.htm)
interfaces reached from the
[Observations](P_Intergraph_CoordSystems_ILeastSquares_Observations.htm)
list. These may be used to evaluate the usefulness of the
transformation.

The [ILeastSquares]{.selflink} interface provides access to check point
pairs as well as the given control point pairs and the transformation
parameters.
:::

::: {#seeAlsoSection .collapsibleAreaRegion}
[![](../icons/SectionExpanded.png){#ID5RBToggle .collapseToggle}See
Also]{.collapsibleRegionTitle onclick="SectionExpandCollapse('ID5RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID5RB', event)"
tabindex="0"}
:::

:::: {#ID5RBSection .collapsibleSection}
#### Reference {#reference .subHeading}

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::
::::
::::::::::::::::::::::::::::
:::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
