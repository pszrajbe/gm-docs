::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  ICopyable[]{#LSTC4B3653C_0}
  [T]{.typeparameter}[]{#LSTC4B3653C_1}
  Interface

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
The [ICopyable[]{#LSTC4B3653C_2}]{.selflink}

T[]{#LSTC4B3653C_3}

generic interface defines a method for copying an item\'s definition
into another instance of the same type item.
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
public interface ICopyable<T>
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Public Interface ICopyable(Of T)
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
generic<typename T>
public interface class ICopyable
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
type ICopyable<'T> =  interface end
```
:::
:::::::::
:::::::::::::::

#### Type Parameters {#type-parameters .subHeading}

[T]{.parameter}
:   An interface (other than this one) implemented on the class which
    also implements this [ICopyable[]{#LSTC4B3653C_4}]{.selflink}
    T[]{#LSTC4B3653C_5}
    generic interface.
::::::::::::::::

The [ICopyable[]{#LSTC4B3653C_6}]{.selflink}

T[]{#LSTC4B3653C_7}

type exposes the following members.

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Methods]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
+-------------------------------------------------+----------------------------------------------------------------+-----------------------+
|                                                 | Name                                                           | Description           |
+=================================================+================================================================+=======================+
| ![Public                                        | [CopyInto](M_Intergraph_CoordSystems_ICopyable_1_CopyInto.htm) | ::: summary           |
| method](../icons/pubmethod.gif "Public method") |                                                                | Copies the properties |
|                                                 |                                                                | of the implementing   |
|                                                 |                                                                | object into another   |
|                                                 |                                                                | instance of the same  |
|                                                 |                                                                | type object. The      |
|                                                 |                                                                | object receiving the  |
|                                                 |                                                                | copied                |
|                                                 |                                                                | characteristics must  |
|                                                 |                                                                | exist before calling  |
|                                                 |                                                                | the **CopyInto**      |
|                                                 |                                                                | method.               |
|                                                 |                                                                | :::                   |
+-------------------------------------------------+----------------------------------------------------------------+-----------------------+

[Top](#PageHeader)
:::

::: {#seeAlsoSection .collapsibleAreaRegion}
[![](../icons/SectionExpanded.png){#ID3RBToggle .collapseToggle}See
Also]{.collapsibleRegionTitle onclick="SectionExpandCollapse('ID3RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID3RB', event)"
tabindex="0"}
:::

:::: {#ID3RBSection .collapsibleSection}
#### Reference {#reference .subHeading}

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::
::::
::::::::::::::::::::::::
:::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
