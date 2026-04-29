::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  LeastSquares[]{#LSTE4EDD61F_0}
  ILeastSquares[]{#LSTE4EDD61F_1}
  ModelTypeValue Property

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Sets or returns the least squares model type using a predefined model
constant.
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
LeastSquaresModelConstants ILeastSquares.ModelTypeValue { get; set; }
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Private Property ModelTypeValue As LeastSquaresModelConstants
    Implements ILeastSquares.ModelTypeValue
    Get
    Set
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private:
virtual property LeastSquaresModelConstants ModelTypeValue {
    LeastSquaresModelConstants get () sealed = ILeastSquares::ModelTypeValue::get;
    void set (LeastSquaresModelConstants value) sealed = ILeastSquares::ModelTypeValue::set;
}
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private abstract ModelTypeValue : LeastSquaresModelConstants with get, set
private override ModelTypeValue : LeastSquaresModelConstants with get, set
```
:::
:::::::::
:::::::::::::::

#### Property Value {#property-value .subHeading}

Type: [LeastSquaresModelConstants](T_Intergraph_CoordSystems_LeastSquaresModelConstants.htm)

#### Implements {#implements .subHeading}

[ILeastSquares[]{#LSTE4EDD61F_2}](P_Intergraph_CoordSystems_ILeastSquares_ModelTypeValue.htm)

ModelTypeValue\
::::::::::::::::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
Changing the value of the **ModelTypeValue** property causes the
[ILeastSquares](T_Intergraph_CoordSystems_ILeastSquares.htm) interface
to mark itself as needing to recalculate the transformation. When the
[ILeastSquares](T_Intergraph_CoordSystems_ILeastSquares.htm) interface
is in this need-to-calculate state, users cannot obtain statistics (such
as residual data) or transform points until the situation has been
rectified by calling the
[CalculateTransformation[]{#LSTE4EDD61F_3}](M_Intergraph_CoordSystems_ILeastSquares_CalculateTransformation.htm)

method.

Changing the model type may have other effects, such as changing the
minimum number of control points needed or introducing the need to set
the [Degree](P_Intergraph_CoordSystems_ILeastSquares_Degree.htm)
property, for example.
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
[ILeastSquares[]{#LSTE4EDD61F_4}](P_Intergraph_CoordSystems_ILeastSquares_ModelTypeString.htm)

ModelTypeString
:::
::::::
::::::::::::::::::::::::::
:::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
