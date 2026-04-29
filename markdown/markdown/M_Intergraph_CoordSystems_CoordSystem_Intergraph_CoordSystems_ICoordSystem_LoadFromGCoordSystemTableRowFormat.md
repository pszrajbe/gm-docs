::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  CoordSystem[]{#LSTAF170251_0}
  ICoordSystem[]{#LSTAF170251_1}
  LoadFromGCoordSystemTableRowFormat Method

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Loads the coordinate system definition from an array of objects
representing a row in an Intergraph Geographic Data Objects (GDO)
coordinate system table. The retrieved data overwrites the current
definition of the coordinate system.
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
void ICoordSystem.LoadFromGCoordSystemTableRowFormat(
    Object[] coordSysTableRow
)
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Private Sub LoadFromGCoordSystemTableRowFormat ( 
    coordSysTableRow As Object()
) Implements ICoordSystem.LoadFromGCoordSystemTableRowFormat
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private:
virtual void LoadFromGCoordSystemTableRowFormat(
    array<Object^>^ coordSysTableRow
) sealed = ICoordSystem::LoadFromGCoordSystemTableRowFormat
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private abstract LoadFromGCoordSystemTableRowFormat : 
        coordSysTableRow : Object[] -> unit 
private override LoadFromGCoordSystemTableRowFormat : 
        coordSysTableRow : Object[] -> unit 
```
:::
:::::::::
:::::::::::::::

#### Parameters {#parameters .subHeading}

[coordSysTableRow]{.parameter}
:   Type: []{#LSTAF170251_2}
    [System[]{#LSTAF170251_3}](https://docs.microsoft.com/dotnet/api/system.object){target="_blank"}
    Object[]{#LSTAF170251_4}
    \
    An array of objects defined from a row in a GDO coordinate system
    table. This array consists of fields from a row in a recordset,
    where the recordset was extracted from the coordinate system table
    of a GDO database.

#### Implements {#implements .subHeading}

[ICoordSystem[]{#LSTAF170251_5}](M_Intergraph_CoordSystems_ICoordSystem_LoadFromGCoordSystemTableRowFormat.htm)

LoadFromGCoordSystemTableRowFormat([]{#LSTAF170251_6}

Object[]{#LSTAF170251_7}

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
associated interfaces are not overwritten (they are not defined in the
GDO specification for its coordinate system table).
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
[ICoordSystem[]{#LSTAF170251_8}](M_Intergraph_CoordSystems_ICoordSystem_FormatGCoordSystemTableRow.htm)

FormatGCoordSystemTableRow([]{#LSTAF170251_9}

Object[]{#LSTAF170251_10}

[]{#LSTAF170251_11}

)
:::
::::::
::::::::::::::::::::::::::
:::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
