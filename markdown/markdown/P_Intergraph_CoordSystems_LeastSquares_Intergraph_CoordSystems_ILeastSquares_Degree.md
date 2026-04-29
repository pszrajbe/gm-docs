::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::::::::::::::::::: pageBody
::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  LeastSquares[]{#LST5DE2A998_0}
  ILeastSquares[]{#LST5DE2A998_1}
  Degree Property

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Sets or returns the degree of the polynomial used when the model type
has been set to one of the polynomial models.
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
int ILeastSquares.Degree { get; set; }
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Private Property Degree As Integer
    Implements ILeastSquares.Degree
    Get
    Set
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private:
virtual property int Degree {
    int get () sealed = ILeastSquares::Degree::get;
    void set (int value) sealed = ILeastSquares::Degree::set;
}
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private abstract Degree : int with get, set
private override Degree : int with get, set
```
:::
:::::::::
:::::::::::::::

#### Property Value {#property-value .subHeading}

Type: [Int32](https://docs.microsoft.com/dotnet/api/system.int32){target="_blank"}

#### Implements {#implements .subHeading}

[ILeastSquares[]{#LST5DE2A998_2}](P_Intergraph_CoordSystems_ILeastSquares_Degree.htm)

Degree\
::::::::::::::::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
The **Degree** property may be set for any of the following models, as
defined by enumerated type values:

- [cslsmLinear2DimNDegPolynomial]{.code}
- [cslsmLinear2DimNDegConformalPolynomial]{.code}
- [cslsm2DimNDegPolynomial]{.code}
- [cslsm2DimNDegConformalPolynomial]{.code}
- [cslsmLinear3DimNDegPolynomial]{.code}
- [cslsm3DimNDegPolynomial]{.code}

Additionally, for the [cslsmLinear2Dim2ndDegPolynomial]{.code} model,
the property always returns the value 2, which is preset and cannot be
reset or changed. Attempts to access the property when any other model
type has been set produce an error.

The **Degree** property value must be greater than zero.

Changing the **Degree** property affects the
[NumberControlPointsNeeded](P_Intergraph_CoordSystems_ILeastSquares_NumberControlPointsNeeded.htm)
property. Thus, for example, increasing the value of the **Degree**
property may cause a need for more control points in order to calculate
the transformation with the new, higher **Degree** value.

Changing the value of the **Degree** property causes the
[ILeastSquares](T_Intergraph_CoordSystems_ILeastSquares.htm) interface
to mark itself as needing to recalculate the transformation. When the
[ILeastSquares](T_Intergraph_CoordSystems_ILeastSquares.htm) interface
is in this need-to-calculate state, users cannot obtain statistics (such
as residual data) or transform points until the situation has been
rectified by calling the
[CalculateTransformation[]{#LST5DE2A998_3}](M_Intergraph_CoordSystems_ILeastSquares_CalculateTransformation.htm)

method.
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
