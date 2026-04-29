::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  UnitAndFormatSpec[]{#LSTAD37FB9B_0}
  IUnitAndFormatSpec[]{#LSTAD37FB9B_1}
  GeogCoordOrder Property

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Sets or returns the default order for entering and displaying geographic
coordinates.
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
CSGeographicOrderConstants IUnitAndFormatSpec.GeogCoordOrder { get; set; }
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Private Property GeogCoordOrder As CSGeographicOrderConstants
    Implements IUnitAndFormatSpec.GeogCoordOrder
    Get
    Set
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private:
virtual property CSGeographicOrderConstants GeogCoordOrder {
    CSGeographicOrderConstants get () sealed = IUnitAndFormatSpec::GeogCoordOrder::get;
    void set (CSGeographicOrderConstants value) sealed = IUnitAndFormatSpec::GeogCoordOrder::set;
}
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private abstract GeogCoordOrder : CSGeographicOrderConstants with get, set
private override GeogCoordOrder : CSGeographicOrderConstants with get, set
```
:::
:::::::::
:::::::::::::::

#### Property Value {#property-value .subHeading}

Type: [CSGeographicOrderConstants](T_Intergraph_CoordSystems_CSGeographicOrderConstants.htm)

#### Implements {#implements .subHeading}

[IUnitAndFormatSpec[]{#LSTAD37FB9B_2}](P_Intergraph_CoordSystems_IUnitAndFormatSpec_GeogCoordOrder.htm)

GeogCoordOrder\
::::::::::::::::

::: {#seeAlsoSection .collapsibleAreaRegion}
[![](../icons/SectionExpanded.png){#ID2RBToggle .collapseToggle}See
Also]{.collapsibleRegionTitle onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

:::::::: {#ID2RBSection .collapsibleSection}
#### Reference {#reference .subHeading}

::: seeAlsoStyle
[UnitAndFormatSpec
Class](T_Intergraph_CoordSystems_UnitAndFormatSpec.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::

::: seeAlsoStyle
[IUnitAndFormatSpec[]{#LSTAD37FB9B_3}](P_Intergraph_CoordSystems_IUnitAndFormatSpec_GeogHemiOption.htm)

GeogHemiOption
:::

::: seeAlsoStyle
[IUnitAndFormatSpec[]{#LSTAD37FB9B_4}](P_Intergraph_CoordSystems_IUnitAndFormatSpec_GeographicPrecision.htm)

GeographicPrecision
:::

::: seeAlsoStyle
[IUnitAndFormatSpec[]{#LSTAD37FB9B_5}](P_Intergraph_CoordSystems_IUnitAndFormatSpec_GeographicUnit.htm)

GeographicUnit
:::
::::::::
::::::::::::::::::::::::::
:::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
