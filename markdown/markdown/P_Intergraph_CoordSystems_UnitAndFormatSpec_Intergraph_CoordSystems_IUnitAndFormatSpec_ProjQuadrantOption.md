::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::::::::::::::::::::: pageBody
::::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  UnitAndFormatSpec[]{#LSTF53788C_0}
  IUnitAndFormatSpec[]{#LSTF53788C_1}
  ProjQuadrantOption Property

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Sets or returns the option controlling the directions and signs of the
projection's X and Y axes used in formatting and parsing projected
coordinate value and point strings.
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
CSProjectionQuadrantConstants IUnitAndFormatSpec.ProjQuadrantOption { get; set; }
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Private Property ProjQuadrantOption As CSProjectionQuadrantConstants
    Implements IUnitAndFormatSpec.ProjQuadrantOption
    Get
    Set
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private:
virtual property CSProjectionQuadrantConstants ProjQuadrantOption {
    CSProjectionQuadrantConstants get () sealed = IUnitAndFormatSpec::ProjQuadrantOption::get;
    void set (CSProjectionQuadrantConstants value) sealed = IUnitAndFormatSpec::ProjQuadrantOption::set;
}
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private abstract ProjQuadrantOption : CSProjectionQuadrantConstants with get, set
private override ProjQuadrantOption : CSProjectionQuadrantConstants with get, set
```
:::
:::::::::
:::::::::::::::

#### Property Value {#property-value .subHeading}

Type: [CSProjectionQuadrantConstants](T_Intergraph_CoordSystems_CSProjectionQuadrantConstants.htm)

#### Implements {#implements .subHeading}

[IUnitAndFormatSpec[]{#LSTF53788C_2}](P_Intergraph_CoordSystems_IUnitAndFormatSpec_ProjQuadrantOption.htm)

ProjQuadrantOption\
::::::::::::::::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
A typical projection quadrant option is X positive east and Y positive
north. Both right-handed and left-handed systems are possible. The order
of coordinates is always (X,Y). No coordinate ordering options are
necessary, since, for example, the quadrant options allow for X to point
south and Y to point west.
:::

::: {#seeAlsoSection .collapsibleAreaRegion}
[![](../icons/SectionExpanded.png){#ID3RBToggle .collapseToggle}See
Also]{.collapsibleRegionTitle onclick="SectionExpandCollapse('ID3RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID3RB', event)"
tabindex="0"}
:::

::::::: {#ID3RBSection .collapsibleSection}
#### Reference {#reference .subHeading}

::: seeAlsoStyle
[UnitAndFormatSpec
Class](T_Intergraph_CoordSystems_UnitAndFormatSpec.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::

::: seeAlsoStyle
[IUnitAndFormatSpec[]{#LSTF53788C_3}](P_Intergraph_CoordSystems_IUnitAndFormatSpec_ProjectionPrecision.htm)

ProjectionPrecision
:::

::: seeAlsoStyle
[IUnitAndFormatSpec[]{#LSTF53788C_4}](P_Intergraph_CoordSystems_IUnitAndFormatSpec_ProjectionUnit.htm)

ProjectionUnit
:::
:::::::
:::::::::::::::::::::::::::
::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
