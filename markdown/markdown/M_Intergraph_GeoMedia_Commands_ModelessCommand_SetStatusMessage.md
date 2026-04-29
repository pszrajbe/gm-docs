::: {#PageHeader .pageHeader}
Intergraph GeoMedia Command Base Classes
:::

:::::::::::::::::::::::: pageBody
::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  ModelessCommand[]{#LST955D2F85_0}
  SetStatusMessage Method

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Displays a message in the GeoMedia status bar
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
public void SetStatusMessage(
    int index,
    string message
)
```
:::

::: {#ID0ECCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Public Sub SetStatusMessage ( 
    index As Integer,
    message As String
)
```
:::

::: {#ID0ECCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
public:
void SetStatusMessage(
    int index, 
    String^ message
)
```
:::
::::::::
:::::::::::::

#### Parameters {#parameters .subHeading}

[index]{.parameter}
:   Type: [System[]{#LST955D2F85_1}]{.nolink}
    Int32\
    The index of the status bar field to display the message in. The
    index is zero-based and has valid values of 0, 1 or 2.

[message]{.parameter}
:   Type: [System[]{#LST955D2F85_2}]{.nolink}
    String\
    The message text to display.
::::::::::::::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
The inheriting command class may call this method at any time to have
GeoMedia display the message in its status bar. The message text is held
by the base class and redisplayed automatically as necessary, for
example when the mouse pointer re-enters a map view. If the message will
remain constant for the lifetime of the command, it may be set in its
Initialize method, e.g. for a command prompt.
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
[ModelessCommand
Class](T_Intergraph_GeoMedia_Commands_ModelessCommand.htm)
:::

::: seeAlsoStyle
[Intergraph.GeoMedia.Commands
Namespace](N_Intergraph_GeoMedia_Commands.htm)
:::
:::::
:::::::::::::::::::::::
::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2019 Intergraph Corporation. All Rights Reserved.
:::
