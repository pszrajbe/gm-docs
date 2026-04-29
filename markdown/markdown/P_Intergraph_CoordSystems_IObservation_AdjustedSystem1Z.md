::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  IObservation[]{#LSTEE8D6D6_0}
  AdjustedSystem1Z Property

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Returns the Z coordinate of the system 1 observation point, as adjusted
by the calculation of the transformation.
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
double AdjustedSystem1Z { get; }
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
ReadOnly Property AdjustedSystem1Z As Double
    Get
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
property double AdjustedSystem1Z {
    double get ();
}
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
abstract AdjustedSystem1Z : float with get
```
:::
:::::::::
:::::::::::::::

#### Property Value {#property-value .subHeading}

Type: [Double](https://docs.microsoft.com/dotnet/api/system.double){target="_blank"}
::::::::::::::::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
Linear models hold system 1 points fixed and therefore do not adjust
them. When the model type of the owning
[ILeastSquares](T_Intergraph_CoordSystems_ILeastSquares.htm) interface
is linear (the
[ILeastSquares](T_Intergraph_CoordSystems_ILeastSquares.htm)
interface\'s
[IsLinear](P_Intergraph_CoordSystems_ILeastSquares_IsLinear.htm)
property returns [true]{.code}) this property returns the unadjusted
system 1 coordinate.

Nonlinear models adjust system 1 control points but do not adjust system
1 check points. When the
[Type](P_Intergraph_CoordSystems_IObservation_Type.htm) property has the
value [cslsoCheckPoint]{.code} this property returns the unadjusted
system 1 coordinate for nonlinear models.

For control points of nonlinear models, the system 1 Z coordinate is
adjusted only if the transformation model is three-dimensional (the
[ILeastSquares](T_Intergraph_CoordSystems_ILeastSquares.htm)
interface\'s [Is3d](P_Intergraph_CoordSystems_ILeastSquares_Is3d.htm)
property returns [true]{.code}). For non-linear two-dimensional models
this property returns the unadjusted system 1 Z control point
coordinate.

This property cannot be accessed when the owning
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
property is [true]{.code}, adding or deleting a constraint in the
[SingleParamConstraintDictionary](P_Intergraph_CoordSystems_ILeastSquares_SingleParamConstraintDictionary.htm),
or changing a constraint value.
:::

::: {#seeAlsoSection .collapsibleAreaRegion}
[![](../icons/SectionExpanded.png){#ID3RBToggle .collapseToggle}See
Also]{.collapsibleRegionTitle onclick="SectionExpandCollapse('ID3RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID3RB', event)"
tabindex="0"}
:::

:::::::::: {#ID3RBSection .collapsibleSection}
#### Reference {#reference .subHeading}

::: seeAlsoStyle
[IObservation Interface](T_Intergraph_CoordSystems_IObservation.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::

::: seeAlsoStyle
[IObservation[]{#LSTEE8D6D6_1}](P_Intergraph_CoordSystems_IObservation_AdjustedSystem1X.htm)

AdjustedSystem1X
:::

::: seeAlsoStyle
[IObservation[]{#LSTEE8D6D6_2}](P_Intergraph_CoordSystems_IObservation_AdjustedSystem1Y.htm)

AdjustedSystem1Y
:::

::: seeAlsoStyle
[IObservation[]{#LSTEE8D6D6_3}](P_Intergraph_CoordSystems_IObservation_AdjustedSystem2X.htm)

AdjustedSystem2X
:::

::: seeAlsoStyle
[IObservation[]{#LSTEE8D6D6_4}](P_Intergraph_CoordSystems_IObservation_AdjustedSystem2Y.htm)

AdjustedSystem2Y
:::

::: seeAlsoStyle
[IObservation[]{#LSTEE8D6D6_5}](P_Intergraph_CoordSystems_IObservation_AdjustedSystem2Z.htm)

AdjustedSystem2Z
:::
::::::::::
::::::::::::::::::::::::::::::
:::::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
