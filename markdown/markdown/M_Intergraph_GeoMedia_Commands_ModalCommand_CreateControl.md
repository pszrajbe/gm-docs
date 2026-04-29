::: {#PageHeader .pageHeader}
Intergraph GeoMedia Command Base Classes
:::

:::::::::::::::::::::: pageBody
::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  ModalCommand[]{#LST57201610_0}
  CreateControl Method

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
The CreateControl method creates a dockable control by the specified
ProgID, Caption and DockLocation with the DockRestrictionsm and appends
it to dockable controls collection of the GeoMedia Application.
:::

**Namespace:**
 [Intergraph.GeoMedia.Commands](N_Intergraph_GeoMedia_Commands.htm)\
**Assembly:**  Intergraph.GeoMedia.Commands (in
Intergraph.GeoMedia.Commands.dll) Version: 16.8

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID1RBToggle
.collapseToggle}Syntax]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID1RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID1RB', event)"
tabindex="0"}
:::

:::::::::::::: {#ID1RBSection .collapsibleSection}
::::::::::::: codeSnippetContainer
:::::: codeSnippetContainerTabs
::: {#ID0ECCA_tab1 .codeSnippetContainerTab}
[C#](#){onclick="javascript:ChangeTab('ID0ECCA','cs','1','3');return false;"}
:::

::: {#ID0ECCA_tab2 .codeSnippetContainerTab}
[VB](#){onclick="javascript:ChangeTab('ID0ECCA','vb','2','3');return false;"}
:::

::: {#ID0ECCA_tab3 .codeSnippetContainerTab}
[C++](#){onclick="javascript:ChangeTab('ID0ECCA','cpp','3','3');return false;"}
:::
::::::

:::::::: codeSnippetContainerCodeContainer
:::: codeSnippetToolBar
::: codeSnippetToolBarText
[Copy](# "Copy"){#ID0ECCA_copyCode .copyCodeSnippet
onclick="javascript:CopyToClipboard('ID0ECCA');return false;"}
:::
::::

::: {#ID0ECCA_code_Div1 .codeSnippetContainerCode style="display: block"}
``` {xml:space="preserve"}
protected virtual DockableControl CreateControl(
    string ProgID,
    string Caption,
    InitialDockingConstants DockLocation,
    DockableControlDockingRestrictionConstants DockRestrictions
)
```
:::

::: {#ID0ECCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Protected Overridable Function CreateControl ( 
    ProgID As String,
    Caption As String,
    DockLocation As InitialDockingConstants,
    DockRestrictions As DockableControlDockingRestrictionConstants
) As DockableControl
```
:::

::: {#ID0ECCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
protected:
virtual DockableControl^ CreateControl(
    String^ ProgID, 
    String^ Caption, 
    InitialDockingConstants DockLocation, 
    DockableControlDockingRestrictionConstants DockRestrictions
)
```
:::
::::::::
:::::::::::::

#### Parameters {#parameters .subHeading}

[ProgID]{.parameter}
:   Type: [System[]{#LST57201610_1}]{.nolink}
    String\
    The programmatic identifier of the dockable control.

[Caption]{.parameter}
:   Type: [System[]{#LST57201610_2}]{.nolink}
    String\
    The caption for the dockable control window.

[DockLocation]{.parameter}
:   Type: [InitialDockingConstants]{.nolink}\
    Initial docking position, whether docked top, right, bottom, left or
    floating.

[DockRestrictions]{.parameter}
:   Type: [DockableControlDockingRestrictionConstants]{.nolink}\
    A mask to restrict subsequent docking of the dockable control window
    to either top, bottom, left, right or floating.

#### Return Value {#return-value .subHeading}

Type: [DockableControl]{.nolink}\
The newly created control if successful, null otherwise
::::::::::::::

::: {#seeAlsoSection .collapsibleAreaRegion}
[![](../icons/SectionExpanded.png){#ID2RBToggle .collapseToggle}See
Also]{.collapsibleRegionTitle onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::::: {#ID2RBSection .collapsibleSection}
#### Reference {#reference .subHeading}

::: seeAlsoStyle
[ModalCommand Class](T_Intergraph_GeoMedia_Commands_ModalCommand.htm)
:::

::: seeAlsoStyle
[Intergraph.GeoMedia.Commands
Namespace](N_Intergraph_GeoMedia_Commands.htm)
:::
:::::
:::::::::::::::::::::
::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2019 Intergraph Corporation. All Rights Reserved.
:::
