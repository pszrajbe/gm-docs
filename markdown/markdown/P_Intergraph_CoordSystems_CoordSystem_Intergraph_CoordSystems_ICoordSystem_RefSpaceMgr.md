::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::::::::::::::::: pageBody
::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  CoordSystem[]{#LST838EA855_0}
  ICoordSystem[]{#LST838EA855_1}
  RefSpaceMgr Property

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Returns the [IRefSpaceMgr](T_Intergraph_CoordSystems_IRefSpaceMgr.htm)
interface for the given
[ICoordSystem](T_Intergraph_CoordSystems_ICoordSystem.htm) interface.
This [IRefSpaceMgr](T_Intergraph_CoordSystems_IRefSpaceMgr.htm)
interface is the means by which the
[ICoordSystem](T_Intergraph_CoordSystems_ICoordSystem.htm) interface
defines and manages the set of reference spaces based on a common
geodetic datum and a set of algorithms for transforming coordinate
points among the members of that local set of reference spaces.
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
IRefSpaceMgr ICoordSystem.RefSpaceMgr { get; }
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Private ReadOnly Property RefSpaceMgr As IRefSpaceMgr
    Implements ICoordSystem.RefSpaceMgr
    Get
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private:
virtual property IRefSpaceMgr^ RefSpaceMgr {
    IRefSpaceMgr^ get () sealed = ICoordSystem::RefSpaceMgr::get;
}
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private abstract RefSpaceMgr : IRefSpaceMgr with get
private override RefSpaceMgr : IRefSpaceMgr with get
```
:::
:::::::::
:::::::::::::::

#### Property Value {#property-value .subHeading}

Type: [IRefSpaceMgr](T_Intergraph_CoordSystems_IRefSpaceMgr.htm)

#### Implements {#implements .subHeading}

[ICoordSystem[]{#LST838EA855_2}](P_Intergraph_CoordSystems_ICoordSystem_RefSpaceMgr.htm)

RefSpaceMgr\
::::::::::::::::

::: {#seeAlsoSection .collapsibleAreaRegion}
[![](../icons/SectionExpanded.png){#ID2RBToggle .collapseToggle}See
Also]{.collapsibleRegionTitle onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::::: {#ID2RBSection .collapsibleSection}
#### Reference {#reference .subHeading}

::: seeAlsoStyle
[CoordSystem Class](T_Intergraph_CoordSystems_CoordSystem.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::
:::::
:::::::::::::::::::::::
::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
