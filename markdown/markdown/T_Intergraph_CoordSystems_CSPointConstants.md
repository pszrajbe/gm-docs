::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::::::::::::::::::::: pageBody
::::::::::::::::::::::::::: {#TopicContent .topicContent}
+-----------------------------------------------------------------------+
| # CSPointConstants Enumeration                                        |
+-----------------------------------------------------------------------+

[]{.introStyle}

::: summary
The **CSPointConstants** enumeration is used with the
[ILinkableTransformation](T_Intergraph_CoordSystems_ILinkableTransformation.htm)
interface\'s [TransformPoint(CSPointConstants, Int32, CSPointConstants,
Int32,
Double[]{#LSTFEF4602B_0}](M_Intergraph_CoordSystems_ILinkableTransformation_TransformPoint.htm)

, Double[]{#LSTFEF4602B_1}

, Double[]{#LSTFEF4602B_2}

), [TransformPoints(CSPointConstants, Int32, CSPointConstants, Int32,
[]{#LSTFEF4602B_3}](M_Intergraph_CoordSystems_ILinkableTransformation_TransformPoints.htm)

Double[]{#LSTFEF4602B_4}

[]{#LSTFEF4602B_5}

), and [IsTransformationValid(CSPointConstants, Int32, CSPointConstants,
Int32)](M_Intergraph_CoordSystems_ILinkableTransformation_IsTransformationValid.htm)
methods as the list of possibly valid point types for these methods of
the interface.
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
public enum CSPointConstants
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Public Enumeration CSPointConstants
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
public enum class CSPointConstants
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
type CSPointConstants
```
:::
:::::::::
:::::::::::::::
::::::::::::::::

::::: {#enumerationSection}
::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Members]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
      Member name            Value   Description
  --- ---------------------- ------- -------------------------------------------------------------------------------------------------------------
      [cspENU]{.selflink}    0       East, North, Unknown height type. Computation base units are meters, meters, meters.
      [cspENO]{.selflink}    1       East, North, Orthometric height. Computation base units are meters, meters, meters.
      [cspENG]{.selflink}    2       East, North, Geometric height. Computation base units are meters, meters, meters.
      [cspLLU]{.selflink}    3       Longitude, Latitude, Unknown height type. Computation base units are radians, radians, meters.
      [cspLLO]{.selflink}    4       Longitude, Latitude, Orthometric height. Computation base units are radians, radians, meters.
      [cspLLG]{.selflink}    5       Longitude, Latitude, Geometric height. Computation base units are radians, radians, meters.
      [cspPAPU]{.selflink}   6       Paper X, Paper Y, Paper scaled height of unknown type. Computation base units are meters, meters, meters.
      [cspPAPO]{.selflink}   7       Paper X, Paper Y, Paper scaled orthometric height. Computation base units are meters, meters, meters.
      [cspPAPG]{.selflink}   8       Paper X, Paper Y, Paper scaled geometric height. Computation base units are meters, meters, meters.
      [cspXYZU]{.selflink}   9       Geocentric x, y, z produced from height of unknown type. Computation base units are meters, meters, meters.
      [cspXYZO]{.selflink}   10      Geocentric x, y, z produced from orthometric height. Computation base units are meters, meters, meters.
      [cspXYZG]{.selflink}   11      Geocentric x, y, z produced from geometric height. Computation base units are meters, meters, meters.
      [cspUOR]{.selflink}    12      Storage space coordinate. Computation base depends upon base storage type and storage resolution.
:::
:::::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID3RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID3RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID3RB', event)"
tabindex="0"}
:::

::: {#ID3RBSection .collapsibleSection}
The types of objects that support the
[ILinkableTransformation](T_Intergraph_CoordSystems_ILinkableTransformation.htm)
interface are reflected in the **CSTransformLinkConstants** enumeration.
These transformation-capable objects are the
[AltCoordSystemPath]{.nolink},
[CoordSystem](T_Intergraph_CoordSystems_CoordSystem.htm),
[DatumTransformation](T_Intergraph_CoordSystems_DatumTransformation.htm),
[LeastSquares](T_Intergraph_CoordSystems_LeastSquares.htm), and
[RefSpaceMgr]{.nolink} objects. Some of these objects are creatable
directly, while others are obtained only from method calls on certain
interfaces. The validity of a particular point type as either input to
or output from a transformation depends upon the configuration of the
object.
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
:::::::::::::::::::::::::::
::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
