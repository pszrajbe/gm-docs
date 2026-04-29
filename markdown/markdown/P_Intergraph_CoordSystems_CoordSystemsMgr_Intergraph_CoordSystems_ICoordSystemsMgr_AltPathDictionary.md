::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  CoordSystemsMgr[]{#LSTC4168266_0}
  ICoordSystemsMgr[]{#LSTC4168266_1}
  AltPathDictionary Property

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Dictionary of named
[IAltCoordSystemPath](T_Intergraph_CoordSystems_IAltCoordSystemPath.htm)
interface references.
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
IDictionary<string, IAltCoordSystemPath> ICoordSystemsMgr.AltPathDictionary { get; }
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Private ReadOnly Property AltPathDictionary As IDictionary(Of String, IAltCoordSystemPath)
    Implements ICoordSystemsMgr.AltPathDictionary
    Get
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private:
virtual property IDictionary<String^, IAltCoordSystemPath^>^ AltPathDictionary {
    IDictionary<String^, IAltCoordSystemPath^>^ get () sealed = ICoordSystemsMgr::AltPathDictionary::get;
}
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private abstract AltPathDictionary : IDictionary<string, IAltCoordSystemPath> with get
private override AltPathDictionary : IDictionary<string, IAltCoordSystemPath> with get
```
:::
:::::::::
:::::::::::::::

#### Property Value {#property-value .subHeading}

Type: [IDictionary](https://docs.microsoft.com/dotnet/api/system.collections.generic.idictionary-2){target="_blank"}[]{#LSTC4168266_2}

[String](https://docs.microsoft.com/dotnet/api/system.string){target="_blank"},
[IAltCoordSystemPath](T_Intergraph_CoordSystems_IAltCoordSystemPath.htm)[]{#LSTC4168266_3}

#### Implements {#implements .subHeading}

[ICoordSystemsMgr[]{#LSTC4168266_4}](P_Intergraph_CoordSystems_ICoordSystemsMgr_AltPathDictionary.htm)

AltPathDictionary\
::::::::::::::::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
Transformation paths are added to the dictionary by using the
[CreateNamedPath(String)](M_Intergraph_CoordSystems_ICoordSystemsMgr_CreateNamedPath.htm)
method of this
[ICoordSystemsMgr](T_Intergraph_CoordSystems_ICoordSystemsMgr.htm)
interface. They may be removed from the dictionary by using the
dictionary\'s
[Remove(T)](https://docs.microsoft.com/dotnet/api/system.collections.generic.icollection-1.remove#system-collections-generic-icollection-1-remove(-0)){target="_blank"}
method.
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
[CoordSystemsMgr Class](T_Intergraph_CoordSystems_CoordSystemsMgr.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::

::: seeAlsoStyle
[ICoordSystemsMgr[]{#LSTC4168266_5}](M_Intergraph_CoordSystems_ICoordSystemsMgr_CreateNamedPath.htm)

CreateNamedPath(String)
:::
::::::
::::::::::::::::::::::::::
:::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
