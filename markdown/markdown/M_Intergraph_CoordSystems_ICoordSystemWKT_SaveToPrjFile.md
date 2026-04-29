::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::::::::::::::::::::: pageBody
::::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  ICoordSystemWKT[]{#LSTE245EE9D_0}
  SaveToPrjFile Method

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Writes the coordinate system definition to a projection file using a
variant of well-known text.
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
void SaveToPrjFile(
    string fileName
)
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Sub SaveToPrjFile ( 
    fileName As String
)
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
void SaveToPrjFile(
    String^ fileName
)
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
abstract SaveToPrjFile : 
        fileName : string -> unit 
```
:::
:::::::::
:::::::::::::::

#### Parameters {#parameters .subHeading}

[fileName]{.parameter}
:   Type: [System[]{#LSTE245EE9D_1}](https://docs.microsoft.com/dotnet/api/system.string){target="_blank"}
    String\
    The name of the file in which to write the coordinate system
    definition. This should include the full path information regarding
    the location of the file within the file system.
::::::::::::::::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
This method writes to an ESRI Projection file. If the file does not
exist, it is created. If the file already exists, its contents are
overwritten.

These projection files typically have a \".prj\" extension. These files
may be used as input to the
[LoadFromFile(String)](M_Intergraph_CoordSystems_ICoordSystem_LoadFromFile.htm)
method.
:::

::: {#seeAlsoSection .collapsibleAreaRegion}
[![](../icons/SectionExpanded.png){#ID3RBToggle .collapseToggle}See
Also]{.collapsibleRegionTitle onclick="SectionExpandCollapse('ID3RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID3RB', event)"
tabindex="0"}
:::

::::::: {#ID3RBSection .collapsibleSection}
#### Reference {#reference .subHeading}

::: seeAlsoStyle
[ICoordSystemWKT
Interface](T_Intergraph_CoordSystems_ICoordSystemWKT.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::

::: seeAlsoStyle
[ICoordSystemWKT[]{#LSTE245EE9D_2}](M_Intergraph_CoordSystems_ICoordSystemWKT_GetWellKnownText.htm)

GetWellKnownText(Boolean)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LSTE245EE9D_3}](M_Intergraph_CoordSystems_ICoordSystem_LoadFromFile.htm)

LoadFromFile(String)
:::
:::::::
:::::::::::::::::::::::::::
::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
