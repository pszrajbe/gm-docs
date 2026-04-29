::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  CoordSystem[]{#LSTC0C3509B_0}
  ICoordSystem[]{#LSTC0C3509B_1}
  FormatGCoordSystemTableRow Method

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Saves the coordinate system definition into an array of objects
representing a row in an Intergraph Geographic Data Objects (GDO)
coordinate system table.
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
void ICoordSystem.FormatGCoordSystemTableRow(
    ref Object[] coordSysTableRow
)
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Private Sub FormatGCoordSystemTableRow ( 
    ByRef coordSysTableRow As Object()
) Implements ICoordSystem.FormatGCoordSystemTableRow
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private:
virtual void FormatGCoordSystemTableRow(
    array<Object^>^% coordSysTableRow
) sealed = ICoordSystem::FormatGCoordSystemTableRow
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private abstract FormatGCoordSystemTableRow : 
        coordSysTableRow : Object[] byref -> unit 
private override FormatGCoordSystemTableRow : 
        coordSysTableRow : Object[] byref -> unit 
```
:::
:::::::::
:::::::::::::::

#### Parameters {#parameters .subHeading}

[coordSysTableRow]{.parameter}
:   Type: []{#LSTC0C3509B_2}
    [System[]{#LSTC0C3509B_3}](https://docs.microsoft.com/dotnet/api/system.object){target="_blank"}
    Object[]{#LSTC0C3509B_4}
    []{#LSTC0C3509B_5}
    \
    An array of objects representing a row in a GDO coordinate system
    table. This array must be allocated by the caller and sized
    according to the definition of the GDO coordinate system table.

#### Implements {#implements .subHeading}

[ICoordSystem[]{#LSTC0C3509B_6}](M_Intergraph_CoordSystems_ICoordSystem_FormatGCoordSystemTableRow.htm)

FormatGCoordSystemTableRow([]{#LSTC0C3509B_7}

Object[]{#LSTC0C3509B_8}

[]{#LSTC0C3509B_9}

)\
::::::::::::::::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
Units and formatting information defined by the coordinate system's
associated interfaces are not a part of this definition (they are not
defined in the GDO specification for its coordinate system table).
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
[CoordSystem Class](T_Intergraph_CoordSystems_CoordSystem.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LSTC0C3509B_10}](M_Intergraph_CoordSystems_ICoordSystem_LoadFromGCoordSystemTableRowFormat.htm)

LoadFromGCoordSystemTableRowFormat([]{#LSTC0C3509B_11}

Object[]{#LSTC0C3509B_12}

)
:::
::::::
::::::::::::::::::::::::::
:::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
