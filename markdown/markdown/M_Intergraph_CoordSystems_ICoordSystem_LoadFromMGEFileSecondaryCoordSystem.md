::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::::::::::::::::::::: pageBody
::::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  ICoordSystem[]{#LST5A3BB462_0}
  LoadFromMGEFileSecondaryCoordSystem Method

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Loads the coordinate system definition from a Modular GIS Environment
(MGE) design file using the secondary coordinate system of the MGE file.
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
void LoadFromMGEFileSecondaryCoordSystem(
    string fileName
)
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Sub LoadFromMGEFileSecondaryCoordSystem ( 
    fileName As String
)
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
void LoadFromMGEFileSecondaryCoordSystem(
    String^ fileName
)
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
abstract LoadFromMGEFileSecondaryCoordSystem : 
        fileName : string -> unit 
```
:::
:::::::::
:::::::::::::::

#### Parameters {#parameters .subHeading}

[fileName]{.parameter}
:   Type: [System[]{#LST5A3BB462_1}](https://docs.microsoft.com/dotnet/api/system.string){target="_blank"}
    String\
    The name of the MGE design file (MicroStation version 8 or earlier)
    from which the secondary coordinate system definition will be
    loaded. This should include the full path information regarding the
    location of the file within the file system.
::::::::::::::::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
Both the **LoadFromMGEFileSecondaryCoordSystem** and
[LoadFromFile(String)](M_Intergraph_CoordSystems_ICoordSystem_LoadFromFile.htm)
methods extract a coordinate system definition from an MGE design file.
The
[LoadFromFile(String)](M_Intergraph_CoordSystems_ICoordSystem_LoadFromFile.htm)
method uses the MGE Coordinate Systems Operations (MCSO) Primary
Coordinate System definition if it is present and establishes defaults
if it is not. That is, it will accept a vanilla, non-MGE MicroStation
design file. It includes design file working units and global origin in
its definition. The **LoadFromMGEFileSecondaryCoordSystem** method uses
the MCSO Secondary Coordinate System definition and raises an error if
it is not found or if the file is not a MicroStation design file. It
does not include design file working units and global origin in its
definition because they do not apply to the MCSO Secondary Coordinate
System. Instead, the
[StorageToCompMatrix](P_Intergraph_CoordSystems_ICoordSystem_StorageToCompMatrix.htm)
is given default values appropriate for the type of the MCSO Secondary
Coordinate System.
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
[ICoordSystem[]{#LST5A3BB462_2}](M_Intergraph_CoordSystems_ICoordSystem_LoadFromFile.htm)

LoadFromFile(String)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LST5A3BB462_3}](M_Intergraph_CoordSystems_ICoordSystem_SaveToFile.htm)

SaveToFile(String)
:::
:::::::
:::::::::::::::::::::::::::
::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
