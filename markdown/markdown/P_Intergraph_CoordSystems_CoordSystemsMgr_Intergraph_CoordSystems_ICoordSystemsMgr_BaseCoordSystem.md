::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::::::::::::::::::: pageBody
::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  CoordSystemsMgr[]{#LST6EC11793_0}
  ICoordSystemsMgr[]{#LST6EC11793_1}
  BaseCoordSystem Property

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Returns the [ICoordSystem](T_Intergraph_CoordSystems_ICoordSystem.htm)
interface for the base coordinate system. The base coordinate system is
the central coordinate system to which all of the alternate coordinate
system paths managed by this
[ICoordSystemsMgr](T_Intergraph_CoordSystems_ICoordSystemsMgr.htm)
interface connect, thus allowing point transformations from the base
coordinate system's reference spaces to alternate reference spaces (and
vice versa).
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
ICoordSystem ICoordSystemsMgr.BaseCoordSystem { get; }
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Private ReadOnly Property BaseCoordSystem As ICoordSystem
    Implements ICoordSystemsMgr.BaseCoordSystem
    Get
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private:
virtual property ICoordSystem^ BaseCoordSystem {
    ICoordSystem^ get () sealed = ICoordSystemsMgr::BaseCoordSystem::get;
}
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private abstract BaseCoordSystem : ICoordSystem with get
private override BaseCoordSystem : ICoordSystem with get
```
:::
:::::::::
:::::::::::::::

#### Property Value {#property-value .subHeading}

Type: [ICoordSystem](T_Intergraph_CoordSystems_ICoordSystem.htm)

#### Implements {#implements .subHeading}

[ICoordSystemsMgr[]{#LST6EC11793_2}](P_Intergraph_CoordSystems_ICoordSystemsMgr_BaseCoordSystem.htm)

BaseCoordSystem\
::::::::::::::::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
It is not possible to change the properties of the base coordinate
system through a direct assignment of a new
[ICoordSystem](T_Intergraph_CoordSystems_ICoordSystem.htm) interface,
since this **BaseCoordSystem** property is read-only. To accomplish
this, use the
[CopyInto(T)](M_Intergraph_CoordSystems_ICopyable_1_CopyInto.htm) method
on the new/redefined
[CoordSystem](T_Intergraph_CoordSystems_CoordSystem.htm) and specify the
**BaseCoordSystem** as the destination argument.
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
[CoordSystemsMgr Class](T_Intergraph_CoordSystems_CoordSystemsMgr.htm)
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
