::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  ICoordSystem[]{#LST3F70F82_0}
  IsEssentiallyIdentical Method

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Returns [true]{.code} if storage coordinates based on the given
coordinate system and this coordinate system would reference the same
location.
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
bool IsEssentiallyIdentical(
    ICoordSystem coordSysToCompare
)
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Function IsEssentiallyIdentical ( 
    coordSysToCompare As ICoordSystem
) As Boolean
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
bool IsEssentiallyIdentical(
    ICoordSystem^ coordSysToCompare
)
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
abstract IsEssentiallyIdentical : 
        coordSysToCompare : ICoordSystem -> bool 
```
:::
:::::::::
:::::::::::::::

#### Parameters {#parameters .subHeading}

[coordSysToCompare]{.parameter}
:   Type: [Intergraph.CoordSystems[]{#LST3F70F82_1}](T_Intergraph_CoordSystems_ICoordSystem.htm)
    ICoordSystem\
    The [ICoordSystem](T_Intergraph_CoordSystems_ICoordSystem.htm)
    interface for the coordinate system with which to compare.

#### Return Value {#return-value .subHeading}

Type: [Boolean](https://docs.microsoft.com/dotnet/api/system.boolean){target="_blank"}\
Boolean [true]{.code} or [false]{.code}.
::::::::::::::::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
Characteristics such as base storage type, storage resolution and data
center, geodetic datum, vertical datum, projection algorithm, and
projection algorithm parameters are considered in this comparison, while
other characteristics such as name, description, paper scale, GUID, GUID
type, and I/O units and formatting are not considered.
:::

::: {#seeAlsoSection .collapsibleAreaRegion}
[![](../icons/SectionExpanded.png){#ID3RBToggle .collapseToggle}See
Also]{.collapsibleRegionTitle onclick="SectionExpandCollapse('ID3RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID3RB', event)"
tabindex="0"}
:::

:::::: {#ID3RBSection .collapsibleSection}
#### Reference {#reference .subHeading}

::: seeAlsoStyle
[ICoordSystem Interface](T_Intergraph_CoordSystems_ICoordSystem.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::

::: seeAlsoStyle
[IEquatable[]{#LST3F70F82_2}](https://docs.microsoft.com/dotnet/api/system.iequatable-1.equals#system-iequatable-1-equals(-0)){target="_blank"}

T[]{#LST3F70F82_3}

[]{#LST3F70F82_4}

Equals(T)
:::
::::::
::::::::::::::::::::::::::
:::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
