::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  CoordSystemsMgr[]{#LST7A2E117D_0}
  ICoordSystemsMgr[]{#LST7A2E117D_1}
  CreateNamedPath Method

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Creates an alternate coordinate system transformation path, adds its
[IAltCoordSystemPath](T_Intergraph_CoordSystems_IAltCoordSystemPath.htm)
interface to the
[AltPathDictionary](P_Intergraph_CoordSystems_ICoordSystemsMgr_AltPathDictionary.htm),
and returns its
[IAltCoordSystemPath](T_Intergraph_CoordSystems_IAltCoordSystemPath.htm)
interface to the caller.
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
IAltCoordSystemPath ICoordSystemsMgr.CreateNamedPath(
    string name
)
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Private Function CreateNamedPath ( 
    name As String
) As IAltCoordSystemPath Implements ICoordSystemsMgr.CreateNamedPath
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private:
virtual IAltCoordSystemPath^ CreateNamedPath(
    String^ name
) sealed = ICoordSystemsMgr::CreateNamedPath
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private abstract CreateNamedPath : 
        name : string -> IAltCoordSystemPath 
private override CreateNamedPath : 
        name : string -> IAltCoordSystemPath 
```
:::
:::::::::
:::::::::::::::

#### Parameters {#parameters .subHeading}

[name]{.parameter}
:   Type: [System[]{#LST7A2E117D_2}](https://docs.microsoft.com/dotnet/api/system.string){target="_blank"}
    String\
    Name for transformation path being created. This name identifies the
    transformation within the
    [AltPathDictionary](P_Intergraph_CoordSystems_ICoordSystemsMgr_AltPathDictionary.htm).

#### Return Value {#return-value .subHeading}

Type: [IAltCoordSystemPath](T_Intergraph_CoordSystems_IAltCoordSystemPath.htm)\
The
[IAltCoordSystemPath](T_Intergraph_CoordSystems_IAltCoordSystemPath.htm)
interface for the transformation path that has been created and added to
the
[AltPathDictionary](P_Intergraph_CoordSystems_ICoordSystemsMgr_AltPathDictionary.htm).

#### Implements {#implements .subHeading}

[ICoordSystemsMgr[]{#LST7A2E117D_3}](M_Intergraph_CoordSystems_ICoordSystemsMgr_CreateNamedPath.htm)

CreateNamedPath(String)\
::::::::::::::::

::: {#seeAlsoSection .collapsibleAreaRegion}
[![](../icons/SectionExpanded.png){#ID2RBToggle .collapseToggle}See
Also]{.collapsibleRegionTitle onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

:::::: {#ID2RBSection .collapsibleSection}
#### Reference {#reference .subHeading}

::: seeAlsoStyle
[CoordSystemsMgr Class](T_Intergraph_CoordSystems_CoordSystemsMgr.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::

::: seeAlsoStyle
[ICoordSystemsMgr[]{#LST7A2E117D_4}](P_Intergraph_CoordSystems_ICoordSystemsMgr_AltPathDictionary.htm)

AltPathDictionary
:::
::::::
::::::::::::::::::::::::
:::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
