::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  LeastSquares[]{#LST27D5240F_0}
  ILeastSquares[]{#LST27D5240F_1}
  HomogeneousParameterMatrix Property

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Returns the transformation in the form of a 4 x 4 matrix. The matrix is
returned as a one-dimensional array of 16 doubles, where the matrix is
laid out in row-major order. For some models (see remarks), the
transformation can only be approximated in this 4 x 4 matrix.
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
double[] ILeastSquares.HomogeneousParameterMatrix { get; }
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Private ReadOnly Property HomogeneousParameterMatrix As Double()
    Implements ILeastSquares.HomogeneousParameterMatrix
    Get
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private:
virtual property array<double>^ HomogeneousParameterMatrix {
    array<double>^ get () sealed = ILeastSquares::HomogeneousParameterMatrix::get;
}
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private abstract HomogeneousParameterMatrix : float[] with get
private override HomogeneousParameterMatrix : float[] with get
```
:::
:::::::::
:::::::::::::::

#### Property Value {#property-value .subHeading}

Type: []{#LST27D5240F_2}

[Double](https://docs.microsoft.com/dotnet/api/system.double){target="_blank"}[]{#LST27D5240F_3}

#### Implements {#implements .subHeading}

[ILeastSquares[]{#LST27D5240F_4}](P_Intergraph_CoordSystems_ILeastSquares_HomogeneousParameterMatrix.htm)

HomogeneousParameterMatrix\
::::::::::::::::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
The **HomogeneousParameterMatrix** only approximates the transformation
for the following models:

- [cslsmProjective]{.code}
- [cslsmLinearProjective]{.code}
- [cslsmLinear2Dim2ndDegPolynomial]{.code}

If the **Degree** property is 2 or higher, the
**HomogeneousParameterMatrix** only approximates the transformation for
the following models:

- [cslsm2DimNDegConformalPolynomial]{.code}
- [cslsm2DimNDegPolynomial]{.code}
- [cslsm3DimNDegPolynomial]{.code}
- [cslsmLinear2DimNDegConformalPolynomial]{.code}
- [cslsmLinear2DimNDegPolynomial]{.code}
- [cslsmLinear3DimNDegPolynomial]{.code}

This property cannot be accessed when the
[ILeastSquares](T_Intergraph_CoordSystems_ILeastSquares.htm) interface
has been put into a state that necessitates recalculation of the
transformation. Actions that can cause this need for recalculation of
the transformation include changing the
[ILeastSquares](T_Intergraph_CoordSystems_ILeastSquares.htm)
interface\'s
[ModelTypeString](P_Intergraph_CoordSystems_ILeastSquares_ModelTypeString.htm),
[ModelTypeValue](P_Intergraph_CoordSystems_ILeastSquares_ModelTypeValue.htm),
[Degree](P_Intergraph_CoordSystems_ILeastSquares_Degree.htm),
[ConstraintsUsage](P_Intergraph_CoordSystems_ILeastSquares_ConstraintsUsage.htm),
or
[WeightsUsage](P_Intergraph_CoordSystems_ILeastSquares_WeightsUsage.htm)
properties, adding a new
[IObservation](T_Intergraph_CoordSystems_IObservation.htm) to the
[Observations](P_Intergraph_CoordSystems_ILeastSquares_Observations.htm)
list, deleting a control point type
[IObservation](T_Intergraph_CoordSystems_IObservation.htm), changing the
properties of an
[IObservation](T_Intergraph_CoordSystems_IObservation.htm) (except for
[Name](P_Intergraph_CoordSystems_IObservation_Name.htm) or
[Description](P_Intergraph_CoordSystems_IObservation_Description.htm)),
or, while the
[ConstraintsUsage](P_Intergraph_CoordSystems_ILeastSquares_ConstraintsUsage.htm)
property is [true]{.code}, adding or deleting a constrain in the
[SingleParamConstraintDictionary](P_Intergraph_CoordSystems_ILeastSquares_SingleParamConstraintDictionary.htm),
or changing a constraint value.
:::

::: {#seeAlsoSection .collapsibleAreaRegion}
[![](../icons/SectionExpanded.png){#ID3RBToggle .collapseToggle}See
Also]{.collapsibleRegionTitle onclick="SectionExpandCollapse('ID3RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID3RB', event)"
tabindex="0"}
:::

:::::: {#ID3RBSection .collapsibleSection}
#### Reference {#reference .subHeading}

::: seeAlsoStyle
[LeastSquares Class](T_Intergraph_CoordSystems_LeastSquares.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::

::: seeAlsoStyle
[ILeastSquares[]{#LST27D5240F_5}](P_Intergraph_CoordSystems_ILeastSquares_HomogeneousParamMatrixType.htm)

HomogeneousParamMatrixType
:::
::::::
::::::::::::::::::::::::::
:::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
