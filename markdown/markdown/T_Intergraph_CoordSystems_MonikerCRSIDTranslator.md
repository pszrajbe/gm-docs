::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::: {#TopicContent .topicContent}
+-----------------------------------------------------------------------+
| # MonikerCRSIDTranslator Class                                        |
+-----------------------------------------------------------------------+

[]{.introStyle}

::: summary
Provides a management for the custom classes implementing
[IMonikerCRSIDTranslator](T_Intergraph_CoordSystems_IMonikerCRSIDTranslator.htm)
interface.
:::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID0RBToggle
.collapseToggle}Inheritance Hierarchy]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID0RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID0RB', event)"
tabindex="0"}
:::

::: {#ID0RBSection .collapsibleSection}
[System[]{#LST3A12253E_0}](https://docs.microsoft.com/dotnet/api/system.object){target="_blank"}

Object\
  [Intergraph.CoordSystems[]{#LST3A12253E_1}]{.selflink}

MonikerCRSIDTranslator\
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
public sealed class MonikerCRSIDTranslator
```
:::

::: {#ID1EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Public NotInheritable Class MonikerCRSIDTranslator
```
:::

::: {#ID1EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
public ref class MonikerCRSIDTranslator sealed
```
:::

::: {#ID1EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
[<SealedAttribute>]
type MonikerCRSIDTranslator =  class end
```
:::
:::::::::
:::::::::::::::
::::::::::::::::

The [MonikerCRSIDTranslator]{.selflink} type exposes the following
members.

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID3RBToggle
.collapseToggle}Methods]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID3RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID3RB', event)"
tabindex="0"}
:::

::: {#ID3RBSection .collapsibleSection}
+---------------------------------------------------------+-------------------------------------------------------------------------------------------------+-------------------------------------+
|                                                         | Name                                                                                            | Description                         |
+=========================================================+=================================================================================================+=====================================+
| ![Public                                                | [GetOrCreateInstance](M_Intergraph_CoordSystems_MonikerCRSIDTranslator_GetOrCreateInstance.htm) | ::: summary                         |
| method](../icons/pubmethod.gif "Public method")![Static |                                                                                                 | Gets existing or create new         |
| member](../icons/static.gif "Static member")            |                                                                                                 | instance of the                     |
|                                                         |                                                                                                 | [MonikerCRSIDTranslator]{.selflink} |
|                                                         |                                                                                                 | class.                              |
|                                                         |                                                                                                 | :::                                 |
+---------------------------------------------------------+-------------------------------------------------------------------------------------------------+-------------------------------------+
| ![Public                                                | [Install](M_Intergraph_CoordSystems_MonikerCRSIDTranslator_Install.htm)                         | ::: summary                         |
| method](../icons/pubmethod.gif "Public method")![Static |                                                                                                 | Installs the custom provider to the |
| member](../icons/static.gif "Static member")            |                                                                                                 | current application\'s config file. |
|                                                         |                                                                                                 | :::                                 |
+---------------------------------------------------------+-------------------------------------------------------------------------------------------------+-------------------------------------+
| ![Public                                                | [MonikerFromCRSID](M_Intergraph_CoordSystems_MonikerCRSIDTranslator_MonikerFromCRSID.htm)       | ::: summary                         |
| method](../icons/pubmethod.gif "Public method")         |                                                                                                 | Returns a moniker and type of CRS   |
|                                                         |                                                                                                 | ID from given CRS ID value.         |
|                                                         |                                                                                                 | :::                                 |
+---------------------------------------------------------+-------------------------------------------------------------------------------------------------+-------------------------------------+
| ![Public                                                | [MonikerToCRSID](M_Intergraph_CoordSystems_MonikerCRSIDTranslator_MonikerToCRSID.htm)           | ::: summary                         |
| method](../icons/pubmethod.gif "Public method")         |                                                                                                 | Returns a string containing the CRS |
|                                                         |                                                                                                 | ID value for the given CRS ID type. |
|                                                         |                                                                                                 | :::                                 |
+---------------------------------------------------------+-------------------------------------------------------------------------------------------------+-------------------------------------+
| ![Public                                                | [Register](M_Intergraph_CoordSystems_MonikerCRSIDTranslator_Register.htm)                       | ::: summary                         |
| method](../icons/pubmethod.gif "Public method")         |                                                                                                 | Temporarily registers the provider. |
|                                                         |                                                                                                 | :::                                 |
+---------------------------------------------------------+-------------------------------------------------------------------------------------------------+-------------------------------------+

[Top](#PageHeader)
:::

::: {#seeAlsoSection .collapsibleAreaRegion}
[![](../icons/SectionExpanded.png){#ID4RBToggle .collapseToggle}See
Also]{.collapsibleRegionTitle onclick="SectionExpandCollapse('ID4RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID4RB', event)"
tabindex="0"}
:::

:::: {#ID4RBSection .collapsibleSection}
#### Reference {#reference .subHeading}

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::
::::
::::::::::::::::::::::::::
:::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
