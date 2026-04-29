::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems Active X Controls API Reference
:::

::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  AxCCSDefCoordSystem[]{#LSTE9B125F2_0}
  IDefineCoordSystem[]{#LSTE9B125F2_1}
  UnitsOfMeasure Property

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Sets or returns the [IUnitsOfMeasure]{.nolink} interface that the
control uses to display lists of available units.
:::

**Namespace:**
 [Intergraph.CoordSystems.AxControls](N_Intergraph_CoordSystems_AxControls.htm)\
**Assembly:**  Intergraph.CoordSystems.AxControls (in
Intergraph.CoordSystems.AxControls.dll) Version: 16.8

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
IUnitsOfMeasure IDefineCoordSystem.UnitsOfMeasure { get; set; }
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Private Property UnitsOfMeasure As IUnitsOfMeasure
    Implements IDefineCoordSystem.UnitsOfMeasure
    Get
    Set
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private:
virtual property IUnitsOfMeasure^ UnitsOfMeasure {
    IUnitsOfMeasure^ get () sealed = IDefineCoordSystem::UnitsOfMeasure::get;
    void set (IUnitsOfMeasure^ value) sealed = IDefineCoordSystem::UnitsOfMeasure::set;
}
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private abstract UnitsOfMeasure : IUnitsOfMeasure with get, set
private override UnitsOfMeasure : IUnitsOfMeasure with get, set
```
:::
:::::::::
:::::::::::::::

#### Property Value {#property-value .subHeading}

Type: [IUnitsOfMeasure]{.nolink}

#### Implements {#implements .subHeading}

[IDefineCoordSystem[]{#LSTE9B125F2_2}](P_Intergraph_CoordSystems_AxControls_IDefineCoordSystem_UnitsOfMeasure.htm)

UnitsOfMeasure\
::::::::::::::::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
This property should be set prior to calling the
[Show[]{#LSTE9B125F2_3}](M_Intergraph_CoordSystems_AxControls_IDefineCoordSystem_Show.htm)

method. If it has not been set and
[Show[]{#LSTE9B125F2_4}](M_Intergraph_CoordSystems_AxControls_IDefineCoordSystem_Show.htm)

is called with either the Storage Space or Units and Formats tab
enabled,
[Show[]{#LSTE9B125F2_5}](M_Intergraph_CoordSystems_AxControls_IDefineCoordSystem_Show.htm)

will return
[dcsretFailure](T_Intergraph_CoordSystems_AxControls_CCSDefCoordSystemReturnConstants.htm).
There is no default [IUnitsOfMeasure]{.nolink} reference.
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
[AxCCSDefCoordSystem
Class](T_Intergraph_CoordSystems_AxControls_AxCCSDefCoordSystem.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems.AxControls
Namespace](N_Intergraph_CoordSystems_AxControls.htm)
:::

::: seeAlsoStyle
[IDefineCoordSystem[]{#LSTE9B125F2_6}](P_Intergraph_CoordSystems_AxControls_IDefineCoordSystem_CoordSystem.htm)

CoordSystem
:::
::::::
::::::::::::::::::::::::::
:::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
