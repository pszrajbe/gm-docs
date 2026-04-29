::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::::: {#TopicContent .topicContent}
+-----------------------------------------------------------------------+
| # IRefSpaceMgr Interface                                              |
+-----------------------------------------------------------------------+

[]{.introStyle}

::: summary
The [IRefSpaceMgr]{.selflink} interface defines a set of reference
spaces based on a common geodetic datum and a set of algorithms for
transforming coordinate points among the members of that local set of
reference spaces. These local reference spaces include the geocentric,
geographic, projection, and paper reference spaces.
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
public interface IRefSpaceMgr
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Public Interface IRefSpaceMgr
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
public interface class IRefSpaceMgr
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
type IRefSpaceMgr =  interface end
```
:::
:::::::::
:::::::::::::::
::::::::::::::::

The [IRefSpaceMgr]{.selflink} type exposes the following members.

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Properties]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
+-------------------------------------------------------+-----------------------------------------------------------------------------+------------------------------------------------------------------------+
|                                                       | Name                                                                        | Description                                                            |
+=======================================================+=============================================================================+========================================================================+
| ![Public                                              | [GeogSpace](P_Intergraph_CoordSystems_IRefSpaceMgr_GeogSpace.htm)           | ::: summary                                                            |
| property](../icons/pubproperty.gif "Public property") |                                                                             | Returns the [IGeogSpace](T_Intergraph_CoordSystems_IGeogSpace.htm)     |
|                                                       |                                                                             | interface used for setting and retrieving parameters that define the   |
|                                                       |                                                                             | geographic reference space associated with the                         |
|                                                       |                                                                             | [IRefSpaceMgr]{.selflink} interface.                                   |
|                                                       |                                                                             | :::                                                                    |
+-------------------------------------------------------+-----------------------------------------------------------------------------+------------------------------------------------------------------------+
| ![Public                                              | [PaperSpace](P_Intergraph_CoordSystems_IRefSpaceMgr_PaperSpace.htm)         | ::: summary                                                            |
| property](../icons/pubproperty.gif "Public property") |                                                                             | Returns the [IPaperSpace](T_Intergraph_CoordSystems_IPaperSpace.htm)   |
|                                                       |                                                                             | interface used for setting and retrieving parameters that define the   |
|                                                       |                                                                             | paper reference space associated with the [IRefSpaceMgr]{.selflink}    |
|                                                       |                                                                             | interface.                                                             |
|                                                       |                                                                             | :::                                                                    |
+-------------------------------------------------------+-----------------------------------------------------------------------------+------------------------------------------------------------------------+
| ![Public                                              | [ProjSpace](P_Intergraph_CoordSystems_IRefSpaceMgr_ProjSpace.htm)           | ::: summary                                                            |
| property](../icons/pubproperty.gif "Public property") |                                                                             | Returns the [IProjSpace](T_Intergraph_CoordSystems_IProjSpace.htm)     |
|                                                       |                                                                             | interface used for setting and retrieving parameters that define the   |
|                                                       |                                                                             | projection reference space associated with the                         |
|                                                       |                                                                             | [IRefSpaceMgr]{.selflink} interface.                                   |
|                                                       |                                                                             | :::                                                                    |
+-------------------------------------------------------+-----------------------------------------------------------------------------+------------------------------------------------------------------------+
| ![Public                                              | [UnitFormatSpec](P_Intergraph_CoordSystems_IRefSpaceMgr_UnitFormatSpec.htm) | ::: summary                                                            |
| property](../icons/pubproperty.gif "Public property") |                                                                             | Returns an                                                             |
|                                                       |                                                                             | [IUnitAndFormatSpec](T_Intergraph_CoordSystems_IUnitAndFormatSpec.htm) |
|                                                       |                                                                             | interface that may be used to define units and formatting options and  |
|                                                       |                                                                             | to parse and format coordinate and measurement values.                 |
|                                                       |                                                                             | :::                                                                    |
+-------------------------------------------------------+-----------------------------------------------------------------------------+------------------------------------------------------------------------+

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
+-------------------------------------------------+---------------------------------------------------------------------------------------------+-----------------------+
|                                                 | Name                                                                                        | Description           |
+=================================================+=============================================================================================+=======================+
| ![Public                                        | [GetMeridianConvergence](M_Intergraph_CoordSystems_IRefSpaceMgr_GetMeridianConvergence.htm) | ::: summary           |
| method](../icons/pubmethod.gif "Public method") |                                                                                             | Returns the meridian  |
|                                                 |                                                                                             | convergence of the    |
|                                                 |                                                                                             | projection reference  |
|                                                 |                                                                                             | space at a specified  |
|                                                 |                                                                                             | geographic point.     |
|                                                 |                                                                                             | This meridian         |
|                                                 |                                                                                             | convergence is the    |
|                                                 |                                                                                             | angle from the        |
|                                                 |                                                                                             | positive Y projection |
|                                                 |                                                                                             | space axis to         |
|                                                 |                                                                                             | geographic North.     |
|                                                 |                                                                                             | :::                   |
+-------------------------------------------------+---------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                        | [GetScaleFactors](M_Intergraph_CoordSystems_IRefSpaceMgr_GetScaleFactors.htm)               | ::: summary           |
| method](../icons/pubmethod.gif "Public method") |                                                                                             | Returns the scale     |
|                                                 |                                                                                             | factors of the        |
|                                                 |                                                                                             | projection reference  |
|                                                 |                                                                                             | space at a specified  |
|                                                 |                                                                                             | geographic point.     |
|                                                 |                                                                                             | These scale factors   |
|                                                 |                                                                                             | reflect the           |
|                                                 |                                                                                             | distortion along the  |
|                                                 |                                                                                             | projected parallel    |
|                                                 |                                                                                             | (k), along the        |
|                                                 |                                                                                             | projected meridian    |
|                                                 |                                                                                             | (h), and in the       |
|                                                 |                                                                                             | projected area (s).   |
|                                                 |                                                                                             | :::                   |
+-------------------------------------------------+---------------------------------------------------------------------------------------------+-----------------------+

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
The [IRefSpaceMgr]{.selflink} interface also provides an
[IUnitAndFormatSpec](T_Intergraph_CoordSystems_IUnitAndFormatSpec.htm)
interface that may be used to format and parse value and point strings
associated with its reference spaces.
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
