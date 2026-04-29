::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  LeastSquares[]{#LST9E9C451_0}
  ILeastSquares[]{#LST9E9C451_1}
  HomogeneousParamMatrixType Property

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Sets or returns the option controlling whether the
[HomogeneousParameterMatrix](P_Intergraph_CoordSystems_ILeastSquares_HomogeneousParameterMatrix.htm)
property is defined for a right-handed or left-handed system.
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
LeastSquaresHomogeneousMatrixConstants ILeastSquares.HomogeneousParamMatrixType { get; set; }
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Private Property HomogeneousParamMatrixType As LeastSquaresHomogeneousMatrixConstants
    Implements ILeastSquares.HomogeneousParamMatrixType
    Get
    Set
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private:
virtual property LeastSquaresHomogeneousMatrixConstants HomogeneousParamMatrixType {
    LeastSquaresHomogeneousMatrixConstants get () sealed = ILeastSquares::HomogeneousParamMatrixType::get;
    void set (LeastSquaresHomogeneousMatrixConstants value) sealed = ILeastSquares::HomogeneousParamMatrixType::set;
}
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private abstract HomogeneousParamMatrixType : LeastSquaresHomogeneousMatrixConstants with get, set
private override HomogeneousParamMatrixType : LeastSquaresHomogeneousMatrixConstants with get, set
```
:::
:::::::::
:::::::::::::::

#### Property Value {#property-value .subHeading}

Type: [LeastSquaresHomogeneousMatrixConstants](T_Intergraph_CoordSystems_LeastSquaresHomogeneousMatrixConstants.htm)

#### Implements {#implements .subHeading}

[ILeastSquares[]{#LST9E9C451_2}](P_Intergraph_CoordSystems_ILeastSquares_HomogeneousParamMatrixType.htm)

HomogeneousParamMatrixType\
::::::::::::::::

::: {#seeAlsoSection .collapsibleAreaRegion}
[![](../icons/SectionExpanded.png){#ID2RBToggle .collapseToggle}See
Also]{.collapsibleRegionTitle onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

:::::: {#ID2RBSection .collapsibleSection}
#### Reference {#reference .subHeading}

::: seeAlsoStyle
[LeastSquares Class](T_Intergraph_CoordSystems_LeastSquares.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::

::: seeAlsoStyle
[ILeastSquares[]{#LST9E9C451_3}](P_Intergraph_CoordSystems_ILeastSquares_HomogeneousParameterMatrix.htm)

HomogeneousParameterMatrix
:::
::::::
::::::::::::::::::::::::
:::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
