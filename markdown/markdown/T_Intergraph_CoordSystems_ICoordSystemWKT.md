::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::: {#TopicContent .topicContent}
+-----------------------------------------------------------------------+
| # ICoordSystemWKT Interface                                           |
+-----------------------------------------------------------------------+

[]{.introStyle}

::: summary
The [ICoordSystemWKT]{.selflink} interface defines methods for
retrieving and defining a GIS coordinate system\'s definition in
Well-Known Text format as loosely defined by the Open GIS Consortium.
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
public interface ICoordSystemWKT
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Public Interface ICoordSystemWKT
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
public interface class ICoordSystemWKT
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
type ICoordSystemWKT =  interface end
```
:::
:::::::::
:::::::::::::::
::::::::::::::::

The [ICoordSystemWKT]{.selflink} type exposes the following members.

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Methods]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
+-------------------------------------------------+------------------------------------------------------------------------------------+-----------------------+
|                                                 | Name                                                                               | Description           |
+=================================================+====================================================================================+=======================+
| ![Public                                        | [GetWellKnownText](M_Intergraph_CoordSystems_ICoordSystemWKT_GetWellKnownText.htm) | ::: summary           |
| method](../icons/pubmethod.gif "Public method") |                                                                                    | Returns a string in   |
|                                                 |                                                                                    | the loosely-defined   |
|                                                 |                                                                                    | Open GIS Consortium   |
|                                                 |                                                                                    | Well-Known Text       |
|                                                 |                                                                                    | format. This string   |
|                                                 |                                                                                    | defines the           |
|                                                 |                                                                                    | coordinate system.    |
|                                                 |                                                                                    | :::                   |
+-------------------------------------------------+------------------------------------------------------------------------------------+-----------------------+
| ![Public                                        | [SaveToPrjFile](M_Intergraph_CoordSystems_ICoordSystemWKT_SaveToPrjFile.htm)       | ::: summary           |
| method](../icons/pubmethod.gif "Public method") |                                                                                    | Writes the coordinate |
|                                                 |                                                                                    | system definition to  |
|                                                 |                                                                                    | a projection file     |
|                                                 |                                                                                    | using a variant of    |
|                                                 |                                                                                    | well-known text.      |
|                                                 |                                                                                    | :::                   |
+-------------------------------------------------+------------------------------------------------------------------------------------+-----------------------+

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
