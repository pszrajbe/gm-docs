::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems Active X Controls API Reference
:::

::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  IDefineCoordSystem[]{#LSTBCD3071A_0}
  Show Method

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Invokes the Define Coordinate System Dialog Control for use.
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
int Show()
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Function Show As Integer
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
int Show()
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
abstract Show : unit -> int 
```
:::
:::::::::
:::::::::::::::

#### Return Value {#return-value .subHeading}

Type: [Int32](https://docs.microsoft.com/dotnet/api/system.int32){target="_blank"}\
An integer value equal to one of the values in the
[CCSDefCoordSystemReturnConstants](T_Intergraph_CoordSystems_AxControls_CCSDefCoordSystemReturnConstants.htm)
enumeration.
::::::::::::::::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
If the
[CoordSystem](P_Intergraph_CoordSystems_AxControls_IDefineCoordSystem_CoordSystem.htm)
property has not been set,
[dcsretFailure](T_Intergraph_CoordSystems_AxControls_CCSDefCoordSystemReturnConstants.htm)
is returned. If the
[UnitsOfMeasure](P_Intergraph_CoordSystems_AxControls_IDefineCoordSystem_UnitsOfMeasure.htm)
property has not been set and either the Storage Space or Units and
Formats tab is enabled,
[dcsretFailure](T_Intergraph_CoordSystems_AxControls_CCSDefCoordSystemReturnConstants.htm)
is returned.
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
[IDefineCoordSystem
Interface](T_Intergraph_CoordSystems_AxControls_IDefineCoordSystem.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems.AxControls
Namespace](N_Intergraph_CoordSystems_AxControls.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems.AxControls[]{#LSTBCD3071A_1}](T_Intergraph_CoordSystems_AxControls_CCSDefCoordSystemReturnConstants.htm)

CCSDefCoordSystemReturnConstants
:::
::::::
::::::::::::::::::::::::::
:::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
