::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::::::::::::::::::: pageBody
::::::::::::::::::::::::: {#TopicContent .topicContent}
+-----------------------------------------------------------------------+
| # CSEPSGCRSTypeConstants Enumeration                                  |
+-----------------------------------------------------------------------+

[]{.introStyle}

::: summary
The **CSEPSGCRSTypeConstants** enumeration is used with the
[CoordSystem](T_Intergraph_CoordSystems_CoordSystem.htm) object\'s
[GetEPSGCRSCode(CSEPSGCRSTypeConstants[]{#LSTE6E98C4E_0}](M_Intergraph_CoordSystems_CoordSystem_GetEPSGCRSCode_1.htm)

, Boolean[]{#LSTE6E98C4E_1}

) method as the list of available EPSG Coordinate Reference System types
that is referenced when the method returns the type for the CRS code it
returns.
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
public enum CSEPSGCRSTypeConstants
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Public Enumeration CSEPSGCRSTypeConstants
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
public enum class CSEPSGCRSTypeConstants
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
type CSEPSGCRSTypeConstants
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
      Member name                 Value   Description
  --- --------------------------- ------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
      [Unknown]{.selflink}        0       Unknown. This type is returned when the [CoordSystem](T_Intergraph_CoordSystems_CoordSystem.htm) object\'s definition does not correspond to an EPSG CRS code.
      [Compound]{.selflink}       1       Compound. This type indicates a specific combination of a 2-dimensional horizontal CRS (which may be projected or geographic) with a 1-dimensional vertical CRS.
      [Geocentric]{.selflink}     2       Geocentric. Our Intergraph.CoordSystems assembly currently does not support EPSG CRS codes for its geocentric model definitions. This enumerated value will be used when such support is added.
      [Geographic2D]{.selflink}   3       Geographic 2-dimensional. This type indicates a geographic (\[longitude, latitude\] or \[latitude, longitude\]) CRS.
      [Geographic3D]{.selflink}   4       Geographic 3-dimensional. This type indicates a geographic (\[longitude, latitude, height\] or \[latitude, longitude, height\]) CRS where the height component is geometric height above the reference ellipsoid.
      [Projected]{.selflink}      5       Projected 2-dimensional. This type indicates a projection plane CRS using a known algorithm that converts between geographic and projection plane coordinates.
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
