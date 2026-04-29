::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::::::::::::::::::::: pageBody
::::::::::::::::::::::::::: {#TopicContent .topicContent}
+-----------------------------------------------------------------------+
| # LeastSquaresWeightsUsageConstants Enumeration                       |
+-----------------------------------------------------------------------+

[]{.introStyle}

::: summary
The **LeastSquaresWeightsUsageConstants** enumeration is used with the
[ILeastSquares](T_Intergraph_CoordSystems_ILeastSquares.htm)
interface\'s
[WeightsUsage](P_Intergraph_CoordSystems_ILeastSquares_WeightsUsage.htm)
property as the list of options available for specifying the weighting
of control point type observations for the calculation of the least
squares transformation.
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
public enum LeastSquaresWeightsUsageConstants
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Public Enumeration LeastSquaresWeightsUsageConstants
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
public enum class LeastSquaresWeightsUsageConstants
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
type LeastSquaresWeightsUsageConstants
```
:::
:::::::::
:::::::::::::::
::::::::::::::::

::::: {#enumerationSection}
::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Members]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
      Member name                           Value   Description
  --- ------------------------------------- ------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
      [cslswNone]{.selflink}                0       The standard deviations for both System 1 and System 2 for all observations are ignored. Internally, weights for all observations are uniformly set to 1.0 to achieve the effect of not giving special weighting to any particular observation.
      [cslswSystem1Only]{.selflink}         1       The System 1 standard deviations are used to weight the System 1 portion of the observations. The System 2 standard deviations are ignored. This option is only valid for non-linear least squares models.
      [cslswSystem2Only]{.selflink}         2       The System 2 standard deviations are used to weight the System 2 portion of the observations. For non-linear models, the System 1 standard deviations are ignored (linear models do not allow the specification of System 1 standard deviations).
      [cslswSystem1AndSystem2]{.selflink}   3       Both the System 1 and System 2 standard deviations are used to weight the observations. This option is only valid for non-linear least squares models.
:::
:::::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID3RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID3RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID3RB', event)"
tabindex="0"}
:::

::: {#ID3RBSection .collapsibleSection}
Weights are computed internally as the reciprocal squares of an
observation's standard deviations. Thus, if a specific point is to be
heavily weighted, then small numerical values should be given for its
standard deviations.
:::

::: {#seeAlsoSection .collapsibleAreaRegion}
[![](../icons/SectionExpanded.png){#ID4RBToggle .collapseToggle}See
Also]{.collapsibleRegionTitle onclick="SectionExpandCollapse('ID4RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID4RB', event)"
tabindex="0"}
:::

:::: {#ID4RBSection .collapsibleSection}
#### Reference {#reference .subHeading}

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::
::::
:::::::::::::::::::::::::::
::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
