::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::: {#TopicContent .topicContent}
+-----------------------------------------------------------------------+
| # IMonikerCRSIDTranslator Interface                                   |
+-----------------------------------------------------------------------+

[]{.introStyle}

::: summary
Encapsulates the conversion from CRS Moniker and CRS ID value.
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
public interface IMonikerCRSIDTranslator
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Public Interface IMonikerCRSIDTranslator
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
public interface class IMonikerCRSIDTranslator
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
type IMonikerCRSIDTranslator =  interface end
```
:::
:::::::::
:::::::::::::::
::::::::::::::::

The [IMonikerCRSIDTranslator]{.selflink} type exposes the following
members.

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Methods]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
+-------------------------------------------------+--------------------------------------------------------------------------------------------+-----------------------+
|                                                 | Name                                                                                       | Description           |
+=================================================+============================================================================================+=======================+
| ![Public                                        | [MonikerFromCRSID](M_Intergraph_CoordSystems_IMonikerCRSIDTranslator_MonikerFromCRSID.htm) | ::: summary           |
| method](../icons/pubmethod.gif "Public method") |                                                                                            | Returns a moniker and |
|                                                 |                                                                                            | type of CRS ID from   |
|                                                 |                                                                                            | given CRS ID value.   |
|                                                 |                                                                                            | :::                   |
+-------------------------------------------------+--------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                        | [MonikerToCRSID](M_Intergraph_CoordSystems_IMonikerCRSIDTranslator_MonikerToCRSID.htm)     | ::: summary           |
| method](../icons/pubmethod.gif "Public method") |                                                                                            | Returns a string      |
|                                                 |                                                                                            | containing the CRS ID |
|                                                 |                                                                                            | value for the given   |
|                                                 |                                                                                            | CRS ID type.          |
|                                                 |                                                                                            | :::                   |
+-------------------------------------------------+--------------------------------------------------------------------------------------------+-----------------------+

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
