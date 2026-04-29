::: {#PageHeader .pageHeader}
Intergraph GeoMedia Command Base Classes
:::

::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::: {#TopicContent .topicContent}
+-----------------------------------------------------------------------+
| # HWNDWrapper Class                                                   |
+-----------------------------------------------------------------------+

[]{.introStyle}

::: summary
Represents a disposable wrapper around an HWND that can construct the
WNDCLASS and HWND, run the WndProc and dispose of the WNDCLASS and HWND.
:::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID0RBToggle
.collapseToggle}Inheritance Hierarchy]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID0RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID0RB', event)"
tabindex="0"}
:::

::: {#ID0RBSection .collapsibleSection}
[System[]{#LSTF41D531E_0}]{.nolink}

Object\
  [Intergraph.GeoMedia.Commands[]{#LSTF41D531E_1}]{.selflink}

HWNDWrapper\
:::

**Namespace:**
 [Intergraph.GeoMedia.Commands](N_Intergraph_GeoMedia_Commands.htm)\
**Assembly:**  Intergraph.GeoMedia.Commands (in
Intergraph.GeoMedia.Commands.dll) Version: 16.8

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Syntax]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

:::::::::::::: {#ID2RBSection .collapsibleSection}
::::::::::::: codeSnippetContainer
:::::: codeSnippetContainerTabs
::: {#ID1ECCA_tab1 .codeSnippetContainerTab}
[C#](#){onclick="javascript:ChangeTab('ID1ECCA','cs','1','3');return false;"}
:::

::: {#ID1ECCA_tab2 .codeSnippetContainerTab}
[VB](#){onclick="javascript:ChangeTab('ID1ECCA','vb','2','3');return false;"}
:::

::: {#ID1ECCA_tab3 .codeSnippetContainerTab}
[C++](#){onclick="javascript:ChangeTab('ID1ECCA','cpp','3','3');return false;"}
:::
::::::

:::::::: codeSnippetContainerCodeContainer
:::: codeSnippetToolBar
::: codeSnippetToolBarText
[Copy](# "Copy"){#ID1ECCA_copyCode .copyCodeSnippet
onclick="javascript:CopyToClipboard('ID1ECCA');return false;"}
:::
::::

::: {#ID1ECCA_code_Div1 .codeSnippetContainerCode style="display: block"}
``` {xml:space="preserve"}
public class HWNDWrapper : IWin32Window
```
:::

::: {#ID1ECCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Public Class HWNDWrapper
    Implements IWin32Window
```
:::

::: {#ID1ECCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
public ref class HWNDWrapper : IWin32Window
```
:::
::::::::
:::::::::::::
::::::::::::::

The [HWNDWrapper]{.selflink} type exposes the following members.

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID3RBToggle
.collapseToggle}Constructors]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID3RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID3RB', event)"
tabindex="0"}
:::

::: {#ID3RBSection .collapsibleSection}
+-------------------------------------------------+---------------------------------------------------------------------+-----------------------+
|                                                 | Name                                                                | Description           |
+=================================================+=====================================================================+=======================+
| ![Public                                        | [HWNDWrapper](M_Intergraph_GeoMedia_Commands_HWNDWrapper__ctor.htm) | ::: summary           |
| method](../icons/pubmethod.gif "Public method") |                                                                     | Initializes a new     |
|                                                 |                                                                     | instance of           |
|                                                 |                                                                     | HWNDWrapper that      |
|                                                 |                                                                     | wraps specified HWND. |
|                                                 |                                                                     | :::                   |
+-------------------------------------------------+---------------------------------------------------------------------+-----------------------+

[Top](#PageHeader)
:::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID4RBToggle
.collapseToggle}Methods]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID4RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID4RB', event)"
tabindex="0"}
:::

::: {#ID4RBSection .collapsibleSection}
+-----------------------------------------------------+----------------------------+-----------------------+
|                                                     | Name                       | Description           |
+=====================================================+============================+=======================+
| ![Public                                            | [Equals]{.nolink}          | ::: summary           |
| method](../icons/pubmethod.gif "Public method")     |                            | Determines whether    |
|                                                     |                            | the specified object  |
|                                                     |                            | is equal to the       |
|                                                     |                            | current object.       |
|                                                     |                            | :::                   |
|                                                     |                            |                       |
|                                                     |                            | (Inherited from       |
|                                                     |                            | [Object]{.nolink}.)   |
+-----------------------------------------------------+----------------------------+-----------------------+
| ![Protected                                         | [Finalize]{.nolink}        | ::: summary           |
| method](../icons/protmethod.gif "Protected method") |                            | Allows an object to   |
|                                                     |                            | try to free resources |
|                                                     |                            | and perform other     |
|                                                     |                            | cleanup operations    |
|                                                     |                            | before it is          |
|                                                     |                            | reclaimed by garbage  |
|                                                     |                            | collection.           |
|                                                     |                            | :::                   |
|                                                     |                            |                       |
|                                                     |                            | (Inherited from       |
|                                                     |                            | [Object]{.nolink}.)   |
+-----------------------------------------------------+----------------------------+-----------------------+
| ![Public                                            | [GetHashCode]{.nolink}     | ::: summary           |
| method](../icons/pubmethod.gif "Public method")     |                            | Serves as the default |
|                                                     |                            | hash function.        |
|                                                     |                            | :::                   |
|                                                     |                            |                       |
|                                                     |                            | (Inherited from       |
|                                                     |                            | [Object]{.nolink}.)   |
+-----------------------------------------------------+----------------------------+-----------------------+
| ![Public                                            | [GetType]{.nolink}         | ::: summary           |
| method](../icons/pubmethod.gif "Public method")     |                            | Gets the              |
|                                                     |                            | [Type]{.nolink} of    |
|                                                     |                            | the current instance. |
|                                                     |                            | :::                   |
|                                                     |                            |                       |
|                                                     |                            | (Inherited from       |
|                                                     |                            | [Object]{.nolink}.)   |
+-----------------------------------------------------+----------------------------+-----------------------+
| ![Protected                                         | [MemberwiseClone]{.nolink} | ::: summary           |
| method](../icons/protmethod.gif "Protected method") |                            | Creates a shallow     |
|                                                     |                            | copy of the current   |
|                                                     |                            | [Object]{.nolink}.    |
|                                                     |                            | :::                   |
|                                                     |                            |                       |
|                                                     |                            | (Inherited from       |
|                                                     |                            | [Object]{.nolink}.)   |
+-----------------------------------------------------+----------------------------+-----------------------+
| ![Public                                            | [ToString]{.nolink}        | ::: summary           |
| method](../icons/pubmethod.gif "Public method")     |                            | Returns a string that |
|                                                     |                            | represents the        |
|                                                     |                            | current object.       |
|                                                     |                            | :::                   |
|                                                     |                            |                       |
|                                                     |                            | (Inherited from       |
|                                                     |                            | [Object]{.nolink}.)   |
+-----------------------------------------------------+----------------------------+-----------------------+

[Top](#PageHeader)
:::

::: {#seeAlsoSection .collapsibleAreaRegion}
[![](../icons/SectionExpanded.png){#ID5RBToggle .collapseToggle}See
Also]{.collapsibleRegionTitle onclick="SectionExpandCollapse('ID5RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID5RB', event)"
tabindex="0"}
:::

:::: {#ID5RBSection .collapsibleSection}
#### Reference {#reference .subHeading}

::: seeAlsoStyle
[Intergraph.GeoMedia.Commands
Namespace](N_Intergraph_GeoMedia_Commands.htm)
:::
::::
::::::::::::::::::::::::::
:::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2019 Intergraph Corporation. All Rights Reserved.
:::
