::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::::::::::::::::::: pageBody
::::::::::::::::::::::::: {#TopicContent .topicContent}
+-----------------------------------------------------------------------+
| # CSValueStringConstants Enumeration                                  |
+-----------------------------------------------------------------------+

[]{.introStyle}

::: summary
The **CSValueStringConstants** enumeration is used with the
[IUnitAndFormatSpec](T_Intergraph_CoordSystems_IUnitAndFormatSpec.htm)
interface's [FormatValueString(CSValueStringConstants,
Double)](M_Intergraph_CoordSystems_IUnitAndFormatSpec_FormatValueString.htm)
and [ParseValueString(CSValueStringConstants, String,
Double[]{#LSTC9F9442F_0}](M_Intergraph_CoordSystems_IUnitAndFormatSpec_ParseValueString.htm)

) methods as the list of the types of value strings that may be
formatted and parsed.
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
public enum CSValueStringConstants
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Public Enumeration CSValueStringConstants
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
public enum class CSValueStringConstants
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
type CSValueStringConstants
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
      Member name                              Value   Description
  --- ---------------------------------------- ------- -------------------------------------------------------------
      [csvsProjectionXCoordinate]{.selflink}   0       Projection X coordinate formatted from or parsed to meters.
      [csvsProjectionYCoordinate]{.selflink}   1       Projection Y coordinate formatted from or parsed to meters.
      [csvsLongitude]{.selflink}               2       Longitude formatted from or parsed to radians.
      [csvsLatitude]{.selflink}                3       Latitude formatted from or parsed to radians.
      [csvsGeocentricXCoordinate]{.selflink}   4       Geocentric X coordinate formatted from or parsed to meters.
      [csvsGeocentricYCoordinate]{.selflink}   5       Geocentric Y coordinate formatted from or parsed to meters.
      [csvsGeocentricZCoordinate]{.selflink}   6       Geocentric Z coordinate formatted from or parsed to meters.
      [csvsPaperXCoordinate]{.selflink}        7       Paper X coordinate formatted from or parsed to meters.
      [csvsPaperYCoordinate]{.selflink}        8       Paper Y coordinate formatted from or parsed to meters.
      [csvsHeight]{.selflink}                  9       Height formatted from or parsed to meters.
      [csvsPaperHeight]{.selflink}             10      Paper height formatted from or parsed to meters.
      [csvsZHeight]{.selflink}                 11      Z-height formatted from or parsed to meters.
      [csvsDistance]{.selflink}                12      Distance formatted from or parsed to meters.
      [csvsPaperDistance]{.selflink}           13      Paper distance formatted from or parsed to meters.
      [csvsAngle]{.selflink}                   14      Angle formatted from or parsed to radians.
      [csvsAzimuth]{.selflink}                 15      Azimuth formatted from or parsed to radians.
      [csvsArea]{.selflink}                    16      Area formatted from or parsed to square meters.
      [csvsPaperArea]{.selflink}               17      Paper Area formatted from or parsed to square meters.
      [csvsVolume]{.selflink}                  18      Volume formatted from or parsed to cubic meters.
      [csvsPaperVolume]{.selflink}             19      Paper volume formatted from or parsed to cubic meters.
      [csvsTime]{.selflink}                    20      Time formatted from or parsed to seconds.
      [csvsBearing]{.selflink}                 21      Bearing formatted from or parsed to radians.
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
