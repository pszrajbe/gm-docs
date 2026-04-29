::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  LeastSquares[]{#LST98B50D1D_0}
  ILeastSquares[]{#LST98B50D1D_1}
  WeightsUsage Property

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Sets or returns the option controlling how the standard deviation values
for control point observations are used as weights in the calculation of
the transformation.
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
LeastSquaresWeightsUsageConstants ILeastSquares.WeightsUsage { get; set; }
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Private Property WeightsUsage As LeastSquaresWeightsUsageConstants
    Implements ILeastSquares.WeightsUsage
    Get
    Set
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private:
virtual property LeastSquaresWeightsUsageConstants WeightsUsage {
    LeastSquaresWeightsUsageConstants get () sealed = ILeastSquares::WeightsUsage::get;
    void set (LeastSquaresWeightsUsageConstants value) sealed = ILeastSquares::WeightsUsage::set;
}
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private abstract WeightsUsage : LeastSquaresWeightsUsageConstants with get, set
private override WeightsUsage : LeastSquaresWeightsUsageConstants with get, set
```
:::
:::::::::
:::::::::::::::

#### Property Value {#property-value .subHeading}

Type: [LeastSquaresWeightsUsageConstants](T_Intergraph_CoordSystems_LeastSquaresWeightsUsageConstants.htm)

#### Implements {#implements .subHeading}

[ILeastSquares[]{#LST98B50D1D_2}](P_Intergraph_CoordSystems_ILeastSquares_WeightsUsage.htm)

WeightsUsage\
::::::::::::::::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
For nonlinear models, standard deviations may be used to weight both
system 1 and system 2 observations. For linear models, only system 2
observations may be weighted. When used, weights are calculated as the
reciprocals of the squares of standard deviation values.

Changing the value of the **WeightsUsage** property causes the
[ILeastSquares](T_Intergraph_CoordSystems_ILeastSquares.htm) interface
to mark itself as needing to recalculate the transformation. When the
[ILeastSquares](T_Intergraph_CoordSystems_ILeastSquares.htm) interface
is in this need-to-calculate state, users cannot obtain statistics (such
as residual data) or transform points until the situation has been
rectified by calling the
[CalculateTransformation[]{#LST98B50D1D_3}](M_Intergraph_CoordSystems_ILeastSquares_CalculateTransformation.htm)

method.

Standard deviation values for system 1 cannot be used to weight system 1
observations when the model type is linear. An attempt to specify
weighting of system 1 observations with a linear model type produces an
error.

If the model type is undefined, any weights usage option may be
selected. However, the option is validated at the time the
[CalculateTransformation[]{#LST98B50D1D_4}](M_Intergraph_CoordSystems_ILeastSquares_CalculateTransformation.htm)

method is called (the model type must be defined then).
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
[ILeastSquares[]{#LST98B50D1D_5}](P_Intergraph_CoordSystems_ILeastSquares_IsLinear.htm)

IsLinear
:::
::::::
::::::::::::::::::::::::::
:::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
