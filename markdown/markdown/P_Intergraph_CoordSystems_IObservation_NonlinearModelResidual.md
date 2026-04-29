::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::::::::::::::::::: pageBody
::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  IObservation[]{#LST3526EF24_0}
  NonlinearModelResidual Property

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Returns the
[INonlinearModelResidual](T_Intergraph_CoordSystems_INonlinearModelResidual.htm)
interface that returns residual information for the
[IObservation](T_Intergraph_CoordSystems_IObservation.htm) if the model
type of the owning
[ILeastSquares](T_Intergraph_CoordSystems_ILeastSquares.htm) interface
is nonlinear.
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
INonlinearModelResidual NonlinearModelResidual { get; }
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
ReadOnly Property NonlinearModelResidual As INonlinearModelResidual
    Get
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
property INonlinearModelResidual^ NonlinearModelResidual {
    INonlinearModelResidual^ get ();
}
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
abstract NonlinearModelResidual : INonlinearModelResidual with get
```
:::
:::::::::
:::::::::::::::

#### Property Value {#property-value .subHeading}

Type: [INonlinearModelResidual](T_Intergraph_CoordSystems_INonlinearModelResidual.htm)
::::::::::::::::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
An attempt to access this property when the least squares model type is
undefined or linear produces an error. The
[IsLinear](P_Intergraph_CoordSystems_ILeastSquares_IsLinear.htm)
property of the owning
[ILeastSquares](T_Intergraph_CoordSystems_ILeastSquares.htm) interface
may be used to determine if the least squares model type is linear.

With nonlinear models, the mathematical assumption is made that neither
system 1 nor system 2 observations are fixed. Thus, in the process of
calculating the transformation, adjustments to observations can be
performed on both system 1 and system 2 coordinates, and residuals may
be measured with respect to these adjustments on both systems.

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

::::: {#ID3RBSection .collapsibleSection}
#### Reference {#reference .subHeading}

::: seeAlsoStyle
[IObservation Interface](T_Intergraph_CoordSystems_IObservation.htm)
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
