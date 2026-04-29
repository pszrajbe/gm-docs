::: {#PageHeader .pageHeader}
Intergraph GeoMedia Command Base Classes
:::

:::::::::::::::::::::::: pageBody
::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  ModelessCommand[]{#LST1B27FE42_0}
  DynamicsInActiveMapviewOnly Property

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Indicates whether the Modeless command should allow the GeoMedia
dynamics function to operate only in the active mapview.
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
public bool DynamicsInActiveMapviewOnly { get; set; }
```
:::

::: {#ID0ECCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Public Property DynamicsInActiveMapviewOnly As Boolean
    Get
    Set
```
:::

::: {#ID0ECCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
public:
property bool DynamicsInActiveMapviewOnly {
    bool get ();
    void set (bool value);
}
```
:::
::::::::
:::::::::::::

#### Property Value {#property-value .subHeading}

Type: [Boolean]{.nolink}\
Set the **DynamicsInActiveMapviewOnly** property to **trye** to have the
inheriting command class honor dynamics in active mapview only. The
defautl value for this property is **false**.
::::::::::::::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
This property should be set once by the inheriting command class, for
example in its constructor or Initialize method, or at any time prior to
the the base classe\'s Activate method being called. Setting this
property any time thereafter will have no effect on the command.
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
