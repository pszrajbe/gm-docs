::: {#PageHeader .pageHeader}
Intergraph GeoMedia Command Base Classes
:::

:::::::::::::::::::::: pageBody
::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  ModalCommand[]{#LST4F55850C_0}
  RestoreEvents Method

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
The IgnoreEvents is invoked to notify the command to resume processing
events for the specified map window.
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
public virtual void RestoreEvents(
    MapWindow rcwMapWindow
)
```
:::

::: {#ID0ECCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Public Overridable Sub RestoreEvents ( 
    rcwMapWindow As MapWindow
)
```
:::

::: {#ID0ECCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
public:
virtual void RestoreEvents(
    MapWindow^ rcwMapWindow
)
```
:::
::::::::
:::::::::::::

#### Parameters {#parameters .subHeading}

[rcwMapWindow]{.parameter}
:   Type: [MapWindow]{.nolink}\
    The map window for which event processing should be resumed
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
