::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::::::::::::::::::: pageBody
::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  LeastSquares[]{#LSTF86325A0_0}
  ILeastSquares[]{#LSTF86325A0_1}
  CalculateTransformation Method

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Validates the current configuration and then applies least squares
mathematics as specified to produce a transformation between system 1
and system 2, using the control-point type
[Observations](P_Intergraph_CoordSystems_ILeastSquares_Observations.htm).
Statistics regarding the transformation are also calculated.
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
void ILeastSquares.CalculateTransformation()
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Private Sub CalculateTransformation
    Implements ILeastSquares.CalculateTransformation
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private:
virtual void CalculateTransformation() sealed = ILeastSquares::CalculateTransformation
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private abstract CalculateTransformation : unit -> unit 
private override CalculateTransformation : unit -> unit 
```
:::
:::::::::
:::::::::::::::

#### Implements {#implements .subHeading}

[ILeastSquares[]{#LSTF86325A0_2}](M_Intergraph_CoordSystems_ILeastSquares_CalculateTransformation.htm)

CalculateTransformation[]{#LSTF86325A0_3}

\
::::::::::::::::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
The transformation parameters and statistics are stored internally and
may be obtained by various other properties.

The elements of the configuration which are validated include
[ModelTypeValue](P_Intergraph_CoordSystems_ILeastSquares_ModelTypeValue.htm),
[Degree](P_Intergraph_CoordSystems_ILeastSquares_Degree.htm) (for
polynomial type models),
[WeightsUsage](P_Intergraph_CoordSystems_ILeastSquares_WeightsUsage.htm),
[ControlPointCount](P_Intergraph_CoordSystems_ILeastSquares_ControlPointCount.htm),
and, if constraints are being used, the
[SingleParamConstraintDictionary](P_Intergraph_CoordSystems_ILeastSquares_SingleParamConstraintDictionary.htm)\'s
[Count](https://docs.microsoft.com/dotnet/api/system.collections.generic.icollection-1.count#system-collections-generic-icollection-1-count){target="_blank"},
and the keys (indices into the
[TransformationParameters](P_Intergraph_CoordSystems_ILeastSquares_TransformationParameters.htm)
array) of the
[SingleParamConstraintDictionary](P_Intergraph_CoordSystems_ILeastSquares_SingleParamConstraintDictionary.htm).

The transformation cannot be calculated if the
[ModelTypeValue](P_Intergraph_CoordSystems_ILeastSquares_ModelTypeValue.htm)
property is set to the value [cslsmUndefined]{.code} (this is equivalent
to the
[ModelTypeString](P_Intergraph_CoordSystems_ILeastSquares_ModelTypeString.htm)
property having the value "Undefined").

The [Degree](P_Intergraph_CoordSystems_ILeastSquares_Degree.htm)
property must be greater than zero for the polynomial model types. The
[ModelTypeValue](P_Intergraph_CoordSystems_ILeastSquares_ModelTypeValue.htm)
values for these models are as follows:

- [cslsmLinear2Dim2ndDegPolynomial]{.code}
- [cslsmLinear2DimNDegPolynomial]{.code}
- [cslsmLinear2DimNDegConformalPolynomial]{.code}
- [cslsm2DimNDegPolynomial]{.code}
- [cslsm2DimNDegConformalPolynomial]{.code}
- [cslsmLinear3DimNDegPolynomial]{.code}
- [cslsm3DimNDegPolynomial]{.code}

The minimum number of control points needed may be determined from the
[NumberControlPointsNeeded](P_Intergraph_CoordSystems_ILeastSquares_NumberControlPointsNeeded.htm)
property. Note that this property is dependent upon the
[ModelTypeValue](P_Intergraph_CoordSystems_ILeastSquares_ModelTypeValue.htm)
and [Degree](P_Intergraph_CoordSystems_ILeastSquares_Degree.htm) (where
appropriate) settings.

The
[WeightsUsage](P_Intergraph_CoordSystems_ILeastSquares_WeightsUsage.htm)
property must not include weighting of system 1 (either the
[cslswSystem1Only]{.code} or [cslswSystem1AndSystem2]{.code} value) if
the [IsLinear](P_Intergraph_CoordSystems_ILeastSquares_IsLinear.htm)
property (which is based upon
[ModelTypeValue](P_Intergraph_CoordSystems_ILeastSquares_ModelTypeValue.htm))
is [true]{.code}.

If the
[ConstraintsUsage](P_Intergraph_CoordSystems_ILeastSquares_ConstraintsUsage.htm)
property is [true]{.code}, then the
[SingleParamConstraintDictionary](P_Intergraph_CoordSystems_ILeastSquares_SingleParamConstraintDictionary.htm)\'s
[Count](https://docs.microsoft.com/dotnet/api/system.collections.generic.icollection-1.count#system-collections-generic-icollection-1-count){target="_blank"}
must be less than the
[NumberTransformationParameters](P_Intergraph_CoordSystems_ILeastSquares_NumberTransformationParameters.htm)
property, and the and the keys (indices into the
[TransformationParameters](P_Intergraph_CoordSystems_ILeastSquares_TransformationParameters.htm)
array) of the
[SingleParamConstraintDictionary](P_Intergraph_CoordSystems_ILeastSquares_SingleParamConstraintDictionary.htm)
must be greater than or equal to zero and less than the
[NumberTransformationParameters](P_Intergraph_CoordSystems_ILeastSquares_NumberTransformationParameters.htm)
property.

When the **CalculateTransformation** method detects a rank-deficient
solution, it raises a
[COMException](https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.comexception){target="_blank"}
whose
[ErrorCode](https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.externalexception.errorcode#system-runtime-interopservices-externalexception-errorcode){target="_blank"}
property is 0x80070057 (hresult = E_INVALIDARG) and whose
[Message](https://docs.microsoft.com/dotnet/api/system.exception.message#system-exception-message){target="_blank"}
property is \"The least squares solution is rank deficient. You may want
to either add more control points or use different control points and
recalculate the transformation.\" This situation may usually be
geometrically interpreted as control points that are so close as to
appear identical in terms of the solution, points which are colinear and
thus cannot influence the solution, and so forth. If it is possible in
this situation, more control points, having different values from those
currently used, should be obtained.
:::

::: {#seeAlsoSection .collapsibleAreaRegion}
[![](../icons/SectionExpanded.png){#ID3RBToggle .collapseToggle}See
Also]{.collapsibleRegionTitle onclick="SectionExpandCollapse('ID3RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID3RB', event)"
tabindex="0"}
:::

::::: {#ID3RBSection .collapsibleSection}
#### Reference {#reference .subHeading}

::: seeAlsoStyle
[LeastSquares Class](T_Intergraph_CoordSystems_LeastSquares.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::
:::::
:::::::::::::::::::::::::
::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
