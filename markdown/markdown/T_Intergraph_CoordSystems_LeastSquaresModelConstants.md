::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::::::::::::::::::: pageBody
::::::::::::::::::::::::: {#TopicContent .topicContent}
+-----------------------------------------------------------------------+
| # LeastSquaresModelConstants Enumeration                              |
+-----------------------------------------------------------------------+

[]{.introStyle}

::: summary
The **LeastSquaresModelConstants** enumeration is used with the
[ILeastSquares](T_Intergraph_CoordSystems_ILeastSquares.htm)
interface\'s
[ModelTypeValue](P_Intergraph_CoordSystems_ILeastSquares_ModelTypeValue.htm)
property as the list of available least squares models.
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
public enum LeastSquaresModelConstants
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Public Enumeration LeastSquaresModelConstants
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
public enum class LeastSquaresModelConstants
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
type LeastSquaresModelConstants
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
      Member name                                           Value   Description
  --- ----------------------------------------------------- ------- -----------------------------------------------------
      [cslsmUndefined]{.selflink}                           0       Undefined.
      [cslsmAffine]{.selflink}                              1       Affine (linear, 2-D).
      [cslsmGeometricallyInterpretedAffine]{.selflink}      2       Geometrically Interpreted Affine (non-linear, 2-D).
      [cslsmHelmert]{.selflink}                             3       Helmert (linear, 2-D).
      [cslsmLinearProjective]{.selflink}                    4       Projective (linear, 2-D).
      [cslsmProjective]{.selflink}                          5       Projective (non-linear, 2-D).
      [cslsmLinear2Dim2ndDegPolynomial]{.selflink}          6       Second-Degree Polynomial (linear, 2-D).
      [cslsmLinear2DimNDegPolynomial]{.selflink}            7       N-Degree Polynomial (linear, 2-D).
      [cslsmLinear2DimNDegConformalPolynomial]{.selflink}   8       N-Degree Conformal Polynomial (linear, 2-D).
      [cslsm2DimNDegPolynomial]{.selflink}                  9       N-Degree Polynomial (non-linear, 2-D).
      [cslsm2DimNDegConformalPolynomial]{.selflink}         10      N-Degree Conformal Polynomial (non-linear, 2-D).
      [cslsmLinear3DimNDegPolynomial]{.selflink}            11      N-Degree Polynomial (linear, 3-D).
      [cslsm3DimNDegPolynomial]{.selflink}                  12      N-Degree Polynomial (non-linear, 3-D).
      [cslsm7ParameterConformal]{.selflink}                 13      Seven-Parameter Conformal (non-linear, 3-D).
      [cslsmBursaWolf]{.selflink}                           14      Bursa-Wolf (non-linear, 3-D).
:::
:::::

::: {#seeAlsoSection .collapsibleAreaRegion}
[![](../icons/SectionExpanded.png){#ID3RBToggle .collapseToggle}See
Also]{.collapsibleRegionTitle onclick="SectionExpandCollapse('ID3RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID3RB', event)"
tabindex="0"}
:::

:::: {#ID3RBSection .collapsibleSection}
#### Reference {#reference .subHeading}

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::
::::
:::::::::::::::::::::::::
::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
