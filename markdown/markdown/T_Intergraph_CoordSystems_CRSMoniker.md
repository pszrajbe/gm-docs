::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::::: {#TopicContent .topicContent}
+-----------------------------------------------------------------------+
| # CRSMoniker Class                                                    |
+-----------------------------------------------------------------------+

[]{.introStyle}

::: summary
The [CRSMoniker]{.selflink} class provides access to static methods that
examine and manipulate CRS moniker strings
:::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID0RBToggle
.collapseToggle}Inheritance Hierarchy]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID0RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID0RB', event)"
tabindex="0"}
:::

::: {#ID0RBSection .collapsibleSection}
[System[]{#LST854FD317_0}](https://docs.microsoft.com/dotnet/api/system.object){target="_blank"}

Object\
  [Intergraph.CoordSystems[]{#LST854FD317_1}]{.selflink}

CRSMoniker\
:::

**Namespace:**
 [Intergraph.CoordSystems](N_Intergraph_CoordSystems.htm)\
**Assembly:**  Intergraph.CoordSystems (in Intergraph.CoordSystems.dll)
Version: 16.8

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Syntax]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

:::::::::::::::: {#ID2RBSection .collapsibleSection}
::::::::::::::: codeSnippetContainer
::::::: codeSnippetContainerTabs
::: {#ID1EDCA_tab1 .codeSnippetContainerTab}
[C#](#){onclick="javascript:ChangeTab('ID1EDCA','cs','1','4');return false;"}
:::

::: {#ID1EDCA_tab2 .codeSnippetContainerTab}
[VB](#){onclick="javascript:ChangeTab('ID1EDCA','vb','2','4');return false;"}
:::

::: {#ID1EDCA_tab3 .codeSnippetContainerTab}
[C++](#){onclick="javascript:ChangeTab('ID1EDCA','cpp','3','4');return false;"}
:::

::: {#ID1EDCA_tab4 .codeSnippetContainerTab}
[F#](#){onclick="javascript:ChangeTab('ID1EDCA','fs','4','4');return false;"}
:::
:::::::

::::::::: codeSnippetContainerCodeContainer
:::: codeSnippetToolBar
::: codeSnippetToolBarText
[Copy](# "Copy"){#ID1EDCA_copyCode .copyCodeSnippet
onclick="javascript:CopyToClipboard('ID1EDCA');return false;"}
:::
::::

::: {#ID1EDCA_code_Div1 .codeSnippetContainerCode style="display: block"}
``` {xml:space="preserve"}
public sealed class CRSMoniker
```
:::

::: {#ID1EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Public NotInheritable Class CRSMoniker
```
:::

::: {#ID1EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
public ref class CRSMoniker sealed
```
:::

::: {#ID1EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
[<SealedAttribute>]
type CRSMoniker =  class end
```
:::
:::::::::
:::::::::::::::
::::::::::::::::

The [CRSMoniker]{.selflink} type exposes the following members.

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID3RBToggle
.collapseToggle}Constructors]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID3RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID3RB', event)"
tabindex="0"}
:::

::: {#ID3RBSection .collapsibleSection}
+-------------------------------------------------+--------------------------------------------------------------+-------------------------+
|                                                 | Name                                                         | Description             |
+=================================================+==============================================================+=========================+
| ![Public                                        | [CRSMoniker](M_Intergraph_CoordSystems_CRSMoniker__ctor.htm) | ::: summary             |
| method](../icons/pubmethod.gif "Public method") |                                                              | Initializes a new       |
|                                                 |                                                              | instance of the         |
|                                                 |                                                              | [CRSMoniker]{.selflink} |
|                                                 |                                                              | class                   |
|                                                 |                                                              | :::                     |
+-------------------------------------------------+--------------------------------------------------------------+-------------------------+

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
+---------------------------------------------------------+---------------------------------------------------------------------------------------------------------------+-----------------------+
|                                                         | Name                                                                                                          | Description           |
+=========================================================+===============================================================================================================+=======================+
| ![Public                                                | [AxesAreSwapped](M_Intergraph_CoordSystems_CRSMoniker_AxesAreSwapped.htm)                                     | ::: summary           |
| method](../icons/pubmethod.gif "Public method")![Static |                                                                                                               | Determines if the CRS |
| member](../icons/static.gif "Static member")            |                                                                                                               | moniker string        |
|                                                         |                                                                                                               | identifies a          |
|                                                         |                                                                                                               | coordinate reference  |
|                                                         |                                                                                                               | system with           |
|                                                         |                                                                                                               | \"swapped\" axis      |
|                                                         |                                                                                                               | order. A coordinate   |
|                                                         |                                                                                                               | reference system has  |
|                                                         |                                                                                                               | \"swapped\" axis      |
|                                                         |                                                                                                               | order if the axes of  |
|                                                         |                                                                                                               | the horizontal        |
|                                                         |                                                                                                               | coordinate system are |
|                                                         |                                                                                                               | opposite of the       |
|                                                         |                                                                                                               | conventional order.   |
|                                                         |                                                                                                               | Examples of           |
|                                                         |                                                                                                               | conventional axis     |
|                                                         |                                                                                                               | order are (x,y),      |
|                                                         |                                                                                                               | (East, North), (Lon,  |
|                                                         |                                                                                                               | Lat), etc. Note that  |
|                                                         |                                                                                                               | axis order and axis   |
|                                                         |                                                                                                               | direction are not the |
|                                                         |                                                                                                               | same thing. A         |
|                                                         |                                                                                                               | horizontal coordinate |
|                                                         |                                                                                                               | system with (West,    |
|                                                         |                                                                                                               | South) axis order has |
|                                                         |                                                                                                               | a conventional order. |
|                                                         |                                                                                                               | :::                   |
+---------------------------------------------------------+---------------------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                                | [IsCRSMonikerEssentiallyIdentical](M_Intergraph_CoordSystems_CRSMoniker_IsCRSMonikerEssentiallyIdentical.htm) | ::: summary           |
| method](../icons/pubmethod.gif "Public method")![Static |                                                                                                               | Compare two CRS       |
| member](../icons/static.gif "Static member")            |                                                                                                               | monikers whether they |
|                                                         |                                                                                                               | are essentially       |
|                                                         |                                                                                                               | identical.            |
|                                                         |                                                                                                               | :::                   |
+---------------------------------------------------------+---------------------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                                | [SwapAxisOrder](M_Intergraph_CoordSystems_CRSMoniker_SwapAxisOrder.htm)                                       | ::: summary           |
| method](../icons/pubmethod.gif "Public method")![Static |                                                                                                               | Swap the axis order   |
| member](../icons/static.gif "Static member")            |                                                                                                               | of the horizontal     |
|                                                         |                                                                                                               | coordinate system of  |
|                                                         |                                                                                                               | a CRS moniker string. |
|                                                         |                                                                                                               | :::                   |
+---------------------------------------------------------+---------------------------------------------------------------------------------------------------------------+-----------------------+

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
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::
::::
::::::::::::::::::::::::::::
:::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
