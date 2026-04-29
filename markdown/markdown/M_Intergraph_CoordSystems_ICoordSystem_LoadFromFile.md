::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::::::::::::::::::::: pageBody
::::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  ICoordSystem[]{#LST5DD25D0C_0}
  LoadFromFile Method

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Loads the coordinate system definition from a file.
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
void LoadFromFile(
    string fileName
)
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Sub LoadFromFile ( 
    fileName As String
)
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
void LoadFromFile(
    String^ fileName
)
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
abstract LoadFromFile : 
        fileName : string -> unit 
```
:::
:::::::::
:::::::::::::::

#### Parameters {#parameters .subHeading}

[fileName]{.parameter}
:   Type: [System[]{#LST5DD25D0C_1}](https://docs.microsoft.com/dotnet/api/system.string){target="_blank"}
    String\
    The name of the file from which the coordinate system definition
    will be loaded. This should include the full path information
    regarding the location of the file within the file system.
::::::::::::::::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
The file from which the coordinate system definition is loaded may be
one of three types:

- An OLE Structured Storage file which contains a specific coordinate
  system substorage. These files typically have a .csf extension. Such a
  file is created by the
  [SaveToFile(String)](M_Intergraph_CoordSystems_ICoordSystem_SaveToFile.htm)
  method.
- A MicroStation design file (version 8 or earlier). Standard design
  file header information is used to define the
  [StorageToCompMatrix](P_Intergraph_CoordSystems_ICoordSystem_StorageToCompMatrix.htm).
  If Modular GIS Environment (MGE) coordinate systems information is
  present, its Primary Coordinate System definition will be used to
  define most [IRefSpaceMgr](T_Intergraph_CoordSystems_IRefSpaceMgr.htm)
  properties, and it will also contribute to the
  [StorageToCompMatrix](P_Intergraph_CoordSystems_ICoordSystem_StorageToCompMatrix.htm).
  Where MGE coordinate system information is not present, the definition
  will typically default to a projected system having an undefined
  projection algorithm.
- An ESRI \".prj\" file. This file is expected to contain a
  well-known-text description of the coordinate system definition.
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
[ICoordSystem Interface](T_Intergraph_CoordSystems_ICoordSystem.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LST5DD25D0C_2}](M_Intergraph_CoordSystems_ICoordSystem_LoadFromMGEFileSecondaryCoordSystem.htm)

LoadFromMGEFileSecondaryCoordSystem(String)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LST5DD25D0C_3}](M_Intergraph_CoordSystems_ICoordSystem_SaveToFile.htm)

SaveToFile(String)
:::
:::::::
:::::::::::::::::::::::::::
::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
