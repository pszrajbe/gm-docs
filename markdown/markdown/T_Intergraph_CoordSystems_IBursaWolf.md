::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::: {#TopicContent .topicContent}
+-----------------------------------------------------------------------+
| # IBursaWolf Interface                                                |
+-----------------------------------------------------------------------+

[]{.introStyle}

::: summary
The [IBursaWolf]{.selflink} interface defines parameters for the
Bursa-Wolf datum transformation model. Bursa-Wolf has seven model
parameters. The first three are shift parameters (between the centers of
two ellipsoids that model the earth), the second three are rotations
(Euler angles of rotation), and the last is the scale difference
(between respective geocentric systems).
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
public interface IBursaWolf
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Public Interface IBursaWolf
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
public interface class IBursaWolf
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
type IBursaWolf =  interface end
```
:::
:::::::::
:::::::::::::::
::::::::::::::::

The [IBursaWolf]{.selflink} type exposes the following members.

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Properties]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
+-------------------------------------------------------+-------------------------------------------------------------------+-----------------------+
|                                                       | Name                                                              | Description           |
+=======================================================+===================================================================+=======================+
| ![Public                                              | [DeltaScale](P_Intergraph_CoordSystems_IBursaWolf_DeltaScale.htm) | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                   | Sets or returns the   |
|                                                       |                                                                   | difference in scale   |
|                                                       |                                                                   | between the initial   |
|                                                       |                                                                   | Cartesian geocentric  |
|                                                       |                                                                   | coordinate system and |
|                                                       |                                                                   | the resultant         |
|                                                       |                                                                   | Cartesian geocentric  |
|                                                       |                                                                   | system.               |
|                                                       |                                                                   | :::                   |
+-------------------------------------------------------+-------------------------------------------------------------------+-----------------------+
| ![Public                                              | [DeltaX](P_Intergraph_CoordSystems_IBursaWolf_DeltaX.htm)         | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                   | Sets or returns the X |
|                                                       |                                                                   | translation between   |
|                                                       |                                                                   | the centers of two    |
|                                                       |                                                                   | reference ellipsoids  |
|                                                       |                                                                   | used in definitions   |
|                                                       |                                                                   | of the respective     |
|                                                       |                                                                   | geodetic datums.      |
|                                                       |                                                                   | :::                   |
+-------------------------------------------------------+-------------------------------------------------------------------+-----------------------+
| ![Public                                              | [DeltaY](P_Intergraph_CoordSystems_IBursaWolf_DeltaY.htm)         | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                   | Sets or returns the Y |
|                                                       |                                                                   | translation between   |
|                                                       |                                                                   | the centers of two    |
|                                                       |                                                                   | reference ellipsoids  |
|                                                       |                                                                   | used in definitions   |
|                                                       |                                                                   | of the respective     |
|                                                       |                                                                   | geodetic datums.      |
|                                                       |                                                                   | :::                   |
+-------------------------------------------------------+-------------------------------------------------------------------+-----------------------+
| ![Public                                              | [DeltaZ](P_Intergraph_CoordSystems_IBursaWolf_DeltaZ.htm)         | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                   | Sets or returns the Z |
|                                                       |                                                                   | translation between   |
|                                                       |                                                                   | the centers of two    |
|                                                       |                                                                   | reference ellipsoids  |
|                                                       |                                                                   | used in definitions   |
|                                                       |                                                                   | of the respective     |
|                                                       |                                                                   | geodetic datums.      |
|                                                       |                                                                   | :::                   |
+-------------------------------------------------------+-------------------------------------------------------------------+-----------------------+
| ![Public                                              | [OmegaX](P_Intergraph_CoordSystems_IBursaWolf_OmegaX.htm)         | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                   | Sets or returns the   |
|                                                       |                                                                   | Euler Angle of        |
|                                                       |                                                                   | rotation about the    |
|                                                       |                                                                   | X-axis applied at the |
|                                                       |                                                                   | origin of the initial |
|                                                       |                                                                   | Cartesian geocentric  |
|                                                       |                                                                   | coordinate system in  |
|                                                       |                                                                   | order to bring it     |
|                                                       |                                                                   | parallel to the       |
|                                                       |                                                                   | resultant Cartesian   |
|                                                       |                                                                   | geocentric coordinate |
|                                                       |                                                                   | system.               |
|                                                       |                                                                   | :::                   |
+-------------------------------------------------------+-------------------------------------------------------------------+-----------------------+
| ![Public                                              | [OmegaY](P_Intergraph_CoordSystems_IBursaWolf_OmegaY.htm)         | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                   | Sets or returns the   |
|                                                       |                                                                   | Euler Angle of        |
|                                                       |                                                                   | rotation about the    |
|                                                       |                                                                   | Y-axis applied at the |
|                                                       |                                                                   | origin of the initial |
|                                                       |                                                                   | Cartesian geocentric  |
|                                                       |                                                                   | coordinate system in  |
|                                                       |                                                                   | order to bring it     |
|                                                       |                                                                   | parallel to the       |
|                                                       |                                                                   | resultant Cartesian   |
|                                                       |                                                                   | geocentric coordinate |
|                                                       |                                                                   | system.               |
|                                                       |                                                                   | :::                   |
+-------------------------------------------------------+-------------------------------------------------------------------+-----------------------+
| ![Public                                              | [OmegaZ](P_Intergraph_CoordSystems_IBursaWolf_OmegaZ.htm)         | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                   | Sets or returns the   |
|                                                       |                                                                   | Euler Angle of        |
|                                                       |                                                                   | rotation about the    |
|                                                       |                                                                   | Z-axis applied at the |
|                                                       |                                                                   | origin of the initial |
|                                                       |                                                                   | Cartesian geocentric  |
|                                                       |                                                                   | coordinate system in  |
|                                                       |                                                                   | order to bring it     |
|                                                       |                                                                   | parallel to the       |
|                                                       |                                                                   | resultant Cartesian   |
|                                                       |                                                                   | geocentric coordinate |
|                                                       |                                                                   | system.               |
|                                                       |                                                                   | :::                   |
+-------------------------------------------------------+-------------------------------------------------------------------+-----------------------+

[Top](#PageHeader)
:::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID3RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID3RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID3RB', event)"
tabindex="0"}
:::

::: {#ID3RBSection .collapsibleSection}
Parameters published for the Coordinate Frame Rotation transformation as
defined in the OGP Surveying and Positioning Guidance Note 7 may be used
with the Bursa-Wolf datum transformation model after conversion into the
appropriate units. Parameters published for the Position Vector
7-parameter transformation as defined in the same document may be used
by conversion into the appropriate units and reversing the signs of the
three rotations.

An [IBursaWolf]{.selflink} interface reference is always obtained from
the
[IDatumTransformation](T_Intergraph_CoordSystems_IDatumTransformation.htm)
interface\'s
[BursaWolf](P_Intergraph_CoordSystems_IDatumTransformation_BursaWolf.htm)
property.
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
