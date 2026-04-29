::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  IObservation[]{#LST5F7D4915_0}
  System1StdDeviationZ Property

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Sets or returns a standard deviation value for the observation's system
1 Z coordinate. This value may be used to weight the system 1
observation for the purpose of calculating the least squares
transformation.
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
double System1StdDeviationZ { get; set; }
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Property System1StdDeviationZ As Double
    Get
    Set
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
property double System1StdDeviationZ {
    double get ();
    void set (double value);
}
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
abstract System1StdDeviationZ : float with get, set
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
A standard deviation value for the observation's system 1 Z coordinate
is used only for three-dimensional transformation models. For
two-dimensional models, this property is not used. The
[Is3d](P_Intergraph_CoordSystems_ILeastSquares_Is3d.htm) property of the
owning [ILeastSquares](T_Intergraph_CoordSystems_ILeastSquares.htm)
interface may be used to determine if the least squares model type is
three-dimensional.

Setting a standard deviation for a system 1 Z coordinate and using it to
weight the system 1 observation is allowed only for nonlinear
transformation models. Linear models hold all system 1 observations
fixed, assuming no variances for them and making no adjustments on them.
An attempt to set this property with a linear model type produces an
error. The
[IsLinear](P_Intergraph_CoordSystems_ILeastSquares_IsLinear.htm)
property of the owning
[ILeastSquares](T_Intergraph_CoordSystems_ILeastSquares.htm) interface
may be used to determine if the least squares model type is linear. This
property may be set when the model type is undefined, but if the model
type is subsequently set to a linear model, the system 1 standard
deviation values are ignored.

Changing the value of the **System1StdDeviationZ** property causes the
owning [ILeastSquares](T_Intergraph_CoordSystems_ILeastSquares.htm)
interface to mark itself as needing to recalculate the transformation.
When the [ILeastSquares](T_Intergraph_CoordSystems_ILeastSquares.htm)
interface is in this need-to-calculate state, users cannot obtain
statistics (such as residual data) or transform points until the
situation has been rectified by calling its
[CalculateTransformation[]{#LST5F7D4915_1}](M_Intergraph_CoordSystems_ILeastSquares_CalculateTransformation.htm)

method.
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
[IObservation[]{#LST5F7D4915_2}](P_Intergraph_CoordSystems_IObservation_System1StdDeviationX.htm)

System1StdDeviationX
:::

::: seeAlsoStyle
[IObservation[]{#LST5F7D4915_3}](P_Intergraph_CoordSystems_IObservation_System1StdDeviationY.htm)

System1StdDeviationY
:::

::: seeAlsoStyle
[IObservation[]{#LST5F7D4915_4}](P_Intergraph_CoordSystems_IObservation_System2StdDeviationX.htm)

System2StdDeviationX
:::

::: seeAlsoStyle
[IObservation[]{#LST5F7D4915_5}](P_Intergraph_CoordSystems_IObservation_System2StdDeviationY.htm)

System2StdDeviationY
:::

::: seeAlsoStyle
[IObservation[]{#LST5F7D4915_6}](P_Intergraph_CoordSystems_IObservation_System2StdDeviationZ.htm)

System2StdDeviationZ
:::
::::::::::
::::::::::::::::::::::::::::::
:::::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
