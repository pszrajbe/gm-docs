::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  UnitAndFormatSpec[]{#LSTB1DA5EAE_0}
  IUnitAndFormatSpec[]{#LSTB1DA5EAE_1}
  AzimuthDirection Property

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Sets or returns the rotational direction (clockwise or counterclockwise)
in which azimuths are reckoned.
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
CSAzimuthDirectionConstants IUnitAndFormatSpec.AzimuthDirection { get; set; }
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Private Property AzimuthDirection As CSAzimuthDirectionConstants
    Implements IUnitAndFormatSpec.AzimuthDirection
    Get
    Set
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private:
virtual property CSAzimuthDirectionConstants AzimuthDirection {
    CSAzimuthDirectionConstants get () sealed = IUnitAndFormatSpec::AzimuthDirection::get;
    void set (CSAzimuthDirectionConstants value) sealed = IUnitAndFormatSpec::AzimuthDirection::set;
}
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private abstract AzimuthDirection : CSAzimuthDirectionConstants with get, set
private override AzimuthDirection : CSAzimuthDirectionConstants with get, set
```
:::
:::::::::
:::::::::::::::

#### Property Value {#property-value .subHeading}

Type: [CSAzimuthDirectionConstants](T_Intergraph_CoordSystems_CSAzimuthDirectionConstants.htm)

#### Implements {#implements .subHeading}

[IUnitAndFormatSpec[]{#LSTB1DA5EAE_2}](P_Intergraph_CoordSystems_IUnitAndFormatSpec_AzimuthDirection.htm)

AzimuthDirection\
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
[IUnitAndFormatSpec[]{#LSTB1DA5EAE_3}](P_Intergraph_CoordSystems_IUnitAndFormatSpec_AzimuthPrecision.htm)

AzimuthPrecision
:::

::: seeAlsoStyle
[IUnitAndFormatSpec[]{#LSTB1DA5EAE_4}](P_Intergraph_CoordSystems_IUnitAndFormatSpec_AzimuthStart.htm)

AzimuthStart
:::

::: seeAlsoStyle
[IUnitAndFormatSpec[]{#LSTB1DA5EAE_5}](P_Intergraph_CoordSystems_IUnitAndFormatSpec_AzimuthUnit.htm)

AzimuthUnit
:::
::::::::
::::::::::::::::::::::::::
:::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
