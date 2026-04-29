::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::::::::::::::::::: pageBody
::::::::::::::::::::::::: {#TopicContent .topicContent}
+-----------------------------------------------------------------------+
| # CSAzimuthDefinitionModeConstants Enumeration                        |
+-----------------------------------------------------------------------+

[]{.introStyle}

::: summary
The **CSAzimuthDefinitionModeConstants** enumeration is used with the
[IProjSpace](T_Intergraph_CoordSystems_IProjSpace.htm) interface\'s
[AzimuthDefinitionMode](P_Intergraph_CoordSystems_IProjSpace_AzimuthDefinitionMode.htm)
property as the list of options available for specifying how the azimuth
angle projection parameter is defined.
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
public enum CSAzimuthDefinitionModeConstants
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Public Enumeration CSAzimuthDefinitionModeConstants
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
public enum class CSAzimuthDefinitionModeConstants
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
type CSAzimuthDefinitionModeConstants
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
  -------------------------------------------------------------------------------------
                    Member name                     Value             Description
  ----------------- ------------------------------- ----------------- -----------------
                    [csadmDirect]{.selflink}        0                 Azimuth value (at
                                                                      specified
                                                                      location for
                                                                      projection) may
                                                                      be set or
                                                                      retrieved
                                                                      directly.

                    [csadmByTwoPoints]{.selflink}   1                 Azimuth value (at
                                                                      specified
                                                                      location for
                                                                      projection) is
                                                                      defined by
                                                                      providing the
                                                                      coordinates of
                                                                      two points.
                                                                      
                                                                      For Oblique
                                                                      Mercator the
                                                                      longitude and
                                                                      latitude of two
                                                                      points along the
                                                                      central line are
                                                                      used. For Local
                                                                      Space Rectangular
                                                                      the longitude,
                                                                      latitude, and
                                                                      geometric height
                                                                      of two points are
                                                                      used. For both
                                                                      projections
                                                                      neither point is
                                                                      required to
                                                                      coincide with the
                                                                      location at which
                                                                      the azimuth angle
                                                                      is measured.
  -------------------------------------------------------------------------------------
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
