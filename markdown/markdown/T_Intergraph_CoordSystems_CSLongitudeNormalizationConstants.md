::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::::::::::::::::::: pageBody
::::::::::::::::::::::::: {#TopicContent .topicContent}
+-----------------------------------------------------------------------+
| # CSLongitudeNormalizationConstants Enumeration                       |
+-----------------------------------------------------------------------+

[]{.introStyle}

::: summary
The **CSLongitudeNormalizationConstants** enumeration is used with
[ICoordSystem](T_Intergraph_CoordSystems_ICoordSystem.htm) interface\'s
[LonNormStorageOption](P_Intergraph_CoordSystems_ICoordSystem_LonNormStorageOption.htm)
property as the list of options available for specifying the longitude
normalization used with storage coordinates that are tied to the
geographic reference space.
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
public enum CSLongitudeNormalizationConstants
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Public Enumeration CSLongitudeNormalizationConstants
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
public enum class CSLongitudeNormalizationConstants
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
type CSLongitudeNormalizationConstants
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
      Member name                                     Value   Description
  --- ----------------------------------------------- ------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
      [cslnZeroTo360LeftInclude]{.selflink}           0       Longitude values are normalized to fall within the range 0 degrees to +360 degrees. The value 0 degrees is included in the acceptable interval and requires no normalization. The value +360 degrees is excluded from the acceptable interval and is normalized, resulting in the value 0 degrees.
      [cslnZeroTo360BothInclude]{.selflink}           1       Longitude values are normalized to fall within the range 0 degrees to +360 degrees. The values 0 degrees and +360 degrees are both included in the acceptable interval and require no normalization.
      [cslnMinus180ToPlus180LeftInclude]{.selflink}   2       Longitude values are normalized to fall within the range -180 degrees to +180 degrees. The value -180 degrees is included in the acceptable interval and requires no normalization. The value +180 degrees is excluded from the acceptable interval and is normalized, resulting in the value -180 degrees.
      [cslnMinus180ToPlus180BothInclude]{.selflink}   3       Longitude values are normalized to fall within the range -180 degrees to +180 degrees. The values -180 degrees and +180 degrees are both included in the acceptable interval and require no normalization.
      [cslnMinus360To0RightInclude]{.selflink}        4       Longitude values are normalized to fall within the range -360 degrees to 0 degrees. The value 0 degrees is included in the acceptable interval and requires no normalization. The value -360 degrees is excluded from the acceptable interval and is normalized, resulting in the value 0 degrees.
      [cslnMinus360To0BothInclude]{.selflink}         5       Longitude values are normalized to fall within the range -360 degrees to 0 degrees. The values -360 degrees and 0 degrees are both included in the acceptable interval and require no normalization.
      [cslnNoLongitudeNormalization]{.selflink}       6       No normalization of longitude values occurs.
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
