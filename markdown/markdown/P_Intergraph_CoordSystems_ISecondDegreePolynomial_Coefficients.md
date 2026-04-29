::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::::::::::::::::::: pageBody
::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  ISecondDegreePolynomial[]{#LST26B03880_0}
  Coefficients Property

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Sets or returns the array of polynomial coefficients used by the
[ISecondDegreePolynomial](T_Intergraph_CoordSystems_ISecondDegreePolynomial.htm)
interface. This is a singly-dimensioned array of double precision
values.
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
double[] Coefficients { get; set; }
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Property Coefficients As Double()
    Get
    Set
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
property array<double>^ Coefficients {
    array<double>^ get ();
    void set (array<double>^ value);
}
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
abstract Coefficients : float[] with get, set
```
:::
:::::::::
:::::::::::::::

#### Property Value {#property-value .subHeading}

Type: []{#LST26B03880_1}

[Double](https://docs.microsoft.com/dotnet/api/system.double){target="_blank"}[]{#LST26B03880_2}
::::::::::::::::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
A Second Degree Conformal Polynomial requires an array of six polynomial
coefficients. A Second Degree (General) Polynomial requires an array of
twelve polynomial coefficients.

When specifying the six coefficients for a Second Degree Conformal
Polynomial, the order of the array should be as follows:

a0,a1,a2,b0,b1,b2

To achieve a First Degree Conformal Polynomial (Helmert) model, the a2
and b2 coefficients should be set to zero.

When specifying the twelve coefficients for a Second Degree (General)
Polynomial, the order of the array should be as follows:

a0,a1,a2,a3,a4,a5,b0,b1,b2,b3,b4,b5

To achieve a First Degree (General) Polynomial (Affine) model, the a3,
a4, a5, b3, b4, and b5 coefficients should be set to zero.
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
[ISecondDegreePolynomial
Interface](T_Intergraph_CoordSystems_ISecondDegreePolynomial.htm)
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
