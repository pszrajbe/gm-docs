::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::::: {#TopicContent .topicContent}
+-----------------------------------------------------------------------+
| # ICoordSystemsMgr Interface                                          |
+-----------------------------------------------------------------------+

[]{.introStyle}

::: summary
The [ICoordSystemsMgr]{.selflink} interface provides properties and
methods for defining transformation paths between a base coordinate
system and a set of alternate (typically different) coordinate systems.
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
public interface ICoordSystemsMgr
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Public Interface ICoordSystemsMgr
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
public interface class ICoordSystemsMgr
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
type ICoordSystemsMgr =  interface end
```
:::
:::::::::
:::::::::::::::
::::::::::::::::

The [ICoordSystemsMgr]{.selflink} type exposes the following members.

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Properties]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
+-------------------------------------------------------+---------------------------------------------------------------------------------------+--------------------------------------------------------------------------+
|                                                       | Name                                                                                  | Description                                                              |
+=======================================================+=======================================================================================+==========================================================================+
| ![Public                                              | [AltPathDictionary](P_Intergraph_CoordSystems_ICoordSystemsMgr_AltPathDictionary.htm) | ::: summary                                                              |
| property](../icons/pubproperty.gif "Public property") |                                                                                       | Dictionary of named                                                      |
|                                                       |                                                                                       | [IAltCoordSystemPath](T_Intergraph_CoordSystems_IAltCoordSystemPath.htm) |
|                                                       |                                                                                       | interface references.                                                    |
|                                                       |                                                                                       | :::                                                                      |
+-------------------------------------------------------+---------------------------------------------------------------------------------------+--------------------------------------------------------------------------+
| ![Public                                              | [BaseCoordSystem](P_Intergraph_CoordSystems_ICoordSystemsMgr_BaseCoordSystem.htm)     | ::: summary                                                              |
| property](../icons/pubproperty.gif "Public property") |                                                                                       | Returns the [ICoordSystem](T_Intergraph_CoordSystems_ICoordSystem.htm)   |
|                                                       |                                                                                       | interface for the base coordinate system. The base coordinate system is  |
|                                                       |                                                                                       | the central coordinate system to which all of the alternate coordinate   |
|                                                       |                                                                                       | system paths managed by this [ICoordSystemsMgr]{.selflink} interface     |
|                                                       |                                                                                       | connect, thus allowing point transformations from the base coordinate    |
|                                                       |                                                                                       | system's reference spaces to alternate reference spaces (and vice        |
|                                                       |                                                                                       | versa).                                                                  |
|                                                       |                                                                                       | :::                                                                      |
+-------------------------------------------------------+---------------------------------------------------------------------------------------+--------------------------------------------------------------------------+

[Top](#PageHeader)
:::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID3RBToggle
.collapseToggle}Methods]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID3RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID3RB', event)"
tabindex="0"}
:::

::: {#ID3RBSection .collapsibleSection}
+-------------------------------------------------+-----------------------------------------------------------------------------------+----------------------------------------------------------------------------------------+
|                                                 | Name                                                                              | Description                                                                            |
+=================================================+===================================================================================+========================================================================================+
| ![Public                                        | [CreateNamedPath](M_Intergraph_CoordSystems_ICoordSystemsMgr_CreateNamedPath.htm) | ::: summary                                                                            |
| method](../icons/pubmethod.gif "Public method") |                                                                                   | Creates an alternate coordinate system transformation path, adds its                   |
|                                                 |                                                                                   | [IAltCoordSystemPath](T_Intergraph_CoordSystems_IAltCoordSystemPath.htm) interface to  |
|                                                 |                                                                                   | the                                                                                    |
|                                                 |                                                                                   | [AltPathDictionary](P_Intergraph_CoordSystems_ICoordSystemsMgr_AltPathDictionary.htm), |
|                                                 |                                                                                   | and returns its                                                                        |
|                                                 |                                                                                   | [IAltCoordSystemPath](T_Intergraph_CoordSystems_IAltCoordSystemPath.htm) interface to  |
|                                                 |                                                                                   | the caller.                                                                            |
|                                                 |                                                                                   | :::                                                                                    |
+-------------------------------------------------+-----------------------------------------------------------------------------------+----------------------------------------------------------------------------------------+

[Top](#PageHeader)
:::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID4RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID4RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID4RB', event)"
tabindex="0"}
:::

::: {#ID4RBSection .collapsibleSection}
The [ICoordSystemsMgr]{.selflink} interface provides access to its base
coordinate system through its
[BaseCoordSystem](P_Intergraph_CoordSystems_ICoordSystemsMgr_BaseCoordSystem.htm)
property. The paths to alternate systems are referenced as
[IAltCoordSystemPath](T_Intergraph_CoordSystems_IAltCoordSystemPath.htm)
interfaces found in the dictionary reached through its
[AltPathDictionary](P_Intergraph_CoordSystems_ICoordSystemsMgr_AltPathDictionary.htm)
property.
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
