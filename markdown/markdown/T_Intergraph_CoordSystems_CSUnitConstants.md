::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::::::::::::::::::: pageBody
::::::::::::::::::::::::: {#TopicContent .topicContent}
+-----------------------------------------------------------------------+
| # CSUnitConstants Enumeration                                         |
+-----------------------------------------------------------------------+

[]{.introStyle}

::: summary
The **CSUnitConstants** enumeration is used with the
[IUnitsOfMeasure](T_Intergraph_CoordSystems_IUnitsOfMeasure.htm)
interface\'s [GetUnitIDs(UnitTypeConstants,
CSUnitConstants)](M_Intergraph_CoordSystems_IUnitsOfMeasure_GetUnitIDs_1.htm)
method to filter a list of units based on their usage. For example,
units for measuring distance on the ground (e.g., kilometers) might not
be appropriate for measuring distance on paper.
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
public enum CSUnitConstants
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Public Enumeration CSUnitConstants
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
public enum class CSUnitConstants
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
type CSUnitConstants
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
      Member name                            Value   Description
  --- -------------------------------------- ------- -----------------------------------------------
      [csuProjectionCoordinate]{.selflink}   0       Units appropriate for projection coordinates.
      [csuGeographicCoordinate]{.selflink}   1       Units appropriate for geographic coordinates.
      [csuGeocentricCoordinate]{.selflink}   2       Units appropriate for geocentric coordinates.
      [csuPaperCoordinate]{.selflink}        3       Units appropriate for paper coordinates.
      [csuHeight]{.selflink}                 4       Units appropriate for height values.
      [csuPaperHeight]{.selflink}            5       Units appropriate for paper height values.
      [csuZHeight]{.selflink}                6       Units appropriate for Z-height values.
      [csuDistance]{.selflink}               7       Units appropriate for distance.
      [csuPaperDistance]{.selflink}          8       Units appropriate for paper distance.
      [csuAngle]{.selflink}                  9       Units appropriate for angles.
      [csuAzimuth]{.selflink}                10      Units appropriate for azimuth.
      [csuArea]{.selflink}                   11      Units appropriate for area.
      [csuPaperArea]{.selflink}              12      Units appropriate for paper area.
      [csuVolume]{.selflink}                 13      Units appropriate for volume.
      [csuPaperVolume]{.selflink}            14      Units appropriate for paper volume.
      [csuTime]{.selflink}                   15      Units appropriate for time.
      [csuBearing]{.selflink}                16      Units appropriate for bearing.
:::
:::::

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
:::::::::::::::::::::::::
::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
