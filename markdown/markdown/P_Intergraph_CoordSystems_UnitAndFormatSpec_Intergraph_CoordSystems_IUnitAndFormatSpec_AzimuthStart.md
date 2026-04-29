::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  UnitAndFormatSpec[]{#LST40969C70_0}
  IUnitAndFormatSpec[]{#LST40969C70_1}
  AzimuthStart Property

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Sets or returns the starting reference position (North, South, East, or
West) for azimuths.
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
CSAzimuthStartConstants IUnitAndFormatSpec.AzimuthStart { get; set; }
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Private Property AzimuthStart As CSAzimuthStartConstants
    Implements IUnitAndFormatSpec.AzimuthStart
    Get
    Set
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private:
virtual property CSAzimuthStartConstants AzimuthStart {
    CSAzimuthStartConstants get () sealed = IUnitAndFormatSpec::AzimuthStart::get;
    void set (CSAzimuthStartConstants value) sealed = IUnitAndFormatSpec::AzimuthStart::set;
}
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private abstract AzimuthStart : CSAzimuthStartConstants with get, set
private override AzimuthStart : CSAzimuthStartConstants with get, set
```
:::
:::::::::
:::::::::::::::

#### Property Value {#property-value .subHeading}

Type: [CSAzimuthStartConstants](T_Intergraph_CoordSystems_CSAzimuthStartConstants.htm)

#### Implements {#implements .subHeading}

[IUnitAndFormatSpec[]{#LST40969C70_2}](P_Intergraph_CoordSystems_IUnitAndFormatSpec_AzimuthStart.htm)

AzimuthStart\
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
[IUnitAndFormatSpec[]{#LST40969C70_3}](P_Intergraph_CoordSystems_IUnitAndFormatSpec_AzimuthDirection.htm)

AzimuthDirection
:::

::: seeAlsoStyle
[IUnitAndFormatSpec[]{#LST40969C70_4}](P_Intergraph_CoordSystems_IUnitAndFormatSpec_AzimuthPrecision.htm)

AzimuthPrecision
:::

::: seeAlsoStyle
[IUnitAndFormatSpec[]{#LST40969C70_5}](P_Intergraph_CoordSystems_IUnitAndFormatSpec_AzimuthUnit.htm)

AzimuthUnit
:::
::::::::
::::::::::::::::::::::::::
:::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
