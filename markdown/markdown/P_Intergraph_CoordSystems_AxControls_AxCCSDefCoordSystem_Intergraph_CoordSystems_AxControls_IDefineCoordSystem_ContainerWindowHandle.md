::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems Active X Controls API Reference
:::

:::::::::::::::::::::::::::: pageBody
::::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  AxCCSDefCoordSystem[]{#LSTCCEEACE6_0}
  IDefineCoordSystem[]{#LSTCCEEACE6_1}
  ContainerWindowHandle Property

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Sets or returns the handle for the container window in which the dialog
will be centered when the
[DialogLeft](P_Intergraph_CoordSystems_AxControls_IDefineCoordSystem_DialogLeft.htm)
and
[DialogTop](P_Intergraph_CoordSystems_AxControls_IDefineCoordSystem_DialogTop.htm)
properties are not used.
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
int IDefineCoordSystem.ContainerWindowHandle { get; set; }
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Private Property ContainerWindowHandle As Integer
    Implements IDefineCoordSystem.ContainerWindowHandle
    Get
    Set
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private:
virtual property int ContainerWindowHandle {
    int get () sealed = IDefineCoordSystem::ContainerWindowHandle::get;
    void set (int value) sealed = IDefineCoordSystem::ContainerWindowHandle::set;
}
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private abstract ContainerWindowHandle : int with get, set
private override ContainerWindowHandle : int with get, set
```
:::
:::::::::
:::::::::::::::

#### Property Value {#property-value .subHeading}

Type: [Int32](https://docs.microsoft.com/dotnet/api/system.int32){target="_blank"}

#### Implements {#implements .subHeading}

[IDefineCoordSystem[]{#LSTCCEEACE6_2}](P_Intergraph_CoordSystems_AxControls_IDefineCoordSystem_ContainerWindowHandle.htm)

ContainerWindowHandle\
::::::::::::::::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
This property is used only when the
[DialogLeft](P_Intergraph_CoordSystems_AxControls_IDefineCoordSystem_DialogLeft.htm)
and
[DialogTop](P_Intergraph_CoordSystems_AxControls_IDefineCoordSystem_DialogTop.htm)
properties both are unused and set to zero. If this property is used and
found to be zero (meaning a null window handle) then the Windows system
attempts to determine the containing window for centering purposes.

The default falue is zero.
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
[AxCCSDefCoordSystem
Class](T_Intergraph_CoordSystems_AxControls_AxCCSDefCoordSystem.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems.AxControls
Namespace](N_Intergraph_CoordSystems_AxControls.htm)
:::

::: seeAlsoStyle
[IDefineCoordSystem[]{#LSTCCEEACE6_3}](P_Intergraph_CoordSystems_AxControls_IDefineCoordSystem_DialogLeft.htm)

DialogLeft
:::

::: seeAlsoStyle
[IDefineCoordSystem[]{#LSTCCEEACE6_4}](P_Intergraph_CoordSystems_AxControls_IDefineCoordSystem_DialogTop.htm)

DialogTop
:::
:::::::
:::::::::::::::::::::::::::
::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
