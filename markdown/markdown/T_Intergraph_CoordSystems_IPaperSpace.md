::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::: {#TopicContent .topicContent}
+-----------------------------------------------------------------------+
| # IPaperSpace Interface                                               |
+-----------------------------------------------------------------------+

[]{.introStyle}

::: summary
The [IPaperSpace]{.selflink} interface defines properties for managing
the nominal paper map scale and the projection-to-paper matrix. That
matrix may be used by other interface implementations to transform
points between projection and paper space.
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
public interface IPaperSpace
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Public Interface IPaperSpace
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
public interface class IPaperSpace
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
type IPaperSpace =  interface end
```
:::
:::::::::
:::::::::::::::
::::::::::::::::

The [IPaperSpace]{.selflink} type exposes the following members.

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Properties]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
+-------------------------------------------------------+----------------------------------------------------------------------------------------------------+-----------------------+
|                                                       | Name                                                                                               | Description           |
+=======================================================+====================================================================================================+=======================+
| ![Public                                              | [NominalMapScaleDenominator](P_Intergraph_CoordSystems_IPaperSpace_NominalMapScaleDenominator.htm) | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                                    | Sets or returns a     |
|                                                       |                                                                                                    | nominal map scale for |
|                                                       |                                                                                                    | readouts and          |
|                                                       |                                                                                                    | measurements. The     |
|                                                       |                                                                                                    | nominal map scale     |
|                                                       |                                                                                                    | allows the placement  |
|                                                       |                                                                                                    | of text or symbology  |
|                                                       |                                                                                                    | with specific         |
|                                                       |                                                                                                    | reference to the      |
|                                                       |                                                                                                    | output map scale.     |
|                                                       |                                                                                                    | :::                   |
+-------------------------------------------------------+----------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [ProjectionToPaperMatrix](P_Intergraph_CoordSystems_IPaperSpace_ProjectionToPaperMatrix.htm)       | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                                    | Sets or returns the   |
|                                                       |                                                                                                    | transformation matrix |
|                                                       |                                                                                                    | between the           |
|                                                       |                                                                                                    | projection and paper  |
|                                                       |                                                                                                    | reference spaces.     |
|                                                       |                                                                                                    | This 4 x 4 matrix     |
|                                                       |                                                                                                    | consists of an array  |
|                                                       |                                                                                                    | of 16 double values   |
|                                                       |                                                                                                    | arranged in           |
|                                                       |                                                                                                    | column-major order.   |
|                                                       |                                                                                                    | :::                   |
+-------------------------------------------------------+----------------------------------------------------------------------------------------------------+-----------------------+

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
