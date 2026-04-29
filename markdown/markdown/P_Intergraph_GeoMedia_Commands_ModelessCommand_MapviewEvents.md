::: {#PageHeader .pageHeader}
Intergraph GeoMedia Command Base Classes
:::

::::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  ModelessCommand[]{#LSTEF84EF43_0}
  MapviewEvents Property

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Gets a reference to the [MapviewEvents]{.nolink} class for listening to
events occurring on the map view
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
protected MapviewEvents MapviewEvents { get; }
```
:::

::: {#ID0ECCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Protected ReadOnly Property MapviewEvents As MapviewEvents
    Get
```
:::

::: {#ID0ECCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
protected:
property MapviewEvents^ MapviewEvents {
    MapviewEvents^ get ();
}
```
:::
::::::::
:::::::::::::

#### Property Value {#property-value .subHeading}

Type: [MapviewEvents]{.nolink}
::::::::::::::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

:::::::: {#ID2RBSection .collapsibleSection}
Use this property to subscribe to Mapview Events, e.g. MouseMove, KeyUp,
etc.

::::::: codeSnippetContainer
:::::: codeSnippetContainerCodeContainer
:::: codeSnippetToolBar
::: codeSnippetToolBarText
[Copy](# "Copy"){#ID0EABABA_copyCode .copyCodeSnippet
onclick="javascript:CopyToClipboard('ID0EABABA');return false;"}
:::
::::

::: {#ID0EABABA_code_Div1 .codeSnippetContainerCode style="display: block"}
``` {xml:space="preserve"}
this.MapviewEvents += new MapviewEvents.MouseUpEventHandler(MapviewEvents_MouseUp);
this.MapviewEvents -= MapviewEvents_MouseUp;
```
:::
::::::
:::::::

Call from Activate/Deactivate or Initialize/Terminate.
::::::::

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
::::::::::::::::::::::::::::
:::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2019 Intergraph Corporation. All Rights Reserved.
:::
