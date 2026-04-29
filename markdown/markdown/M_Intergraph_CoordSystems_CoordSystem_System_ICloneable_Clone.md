::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::::::::::::::::::::: pageBody
::::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  CoordSystem[]{#LSTD7273E51_0}
  ICloneable[]{#LSTD7273E51_1}
  Clone Method

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Creates a new [CoordSystem](T_Intergraph_CoordSystems_CoordSystem.htm)
object identical to this one.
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
Object ICloneable.Clone()
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Private Function Clone As Object Implements ICloneable.Clone
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private:
virtual Object^ Clone() sealed = ICloneable::Clone
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private abstract Clone : unit -> Object 
private override Clone : unit -> Object 
```
:::
:::::::::
:::::::::::::::

#### Return Value {#return-value .subHeading}

Type: [Object](https://docs.microsoft.com/dotnet/api/system.object){target="_blank"}\
New [CoordSystem](T_Intergraph_CoordSystems_CoordSystem.htm) as
[Object](https://docs.microsoft.com/dotnet/api/system.object){target="_blank"}.

#### Implements {#implements .subHeading}

[ICloneable[]{#LSTD7273E51_2}](https://docs.microsoft.com/dotnet/api/system.icloneable.clone#system-icloneable-clone){target="_blank"}

Clone[]{#LSTD7273E51_3}

\
::::::::::::::::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
Upon return, the new coordinate system\'s definition is identical to
that of its source. If the user subsequently changes the clone\'s
parameters in any way (including parameters reached through its
[IRefSpaceMgr](T_Intergraph_CoordSystems_IRefSpaceMgr.htm) interface and
that interface\'s associated interfaces) then its
[ChangeGUID[]{#LSTD7273E51_4}](M_Intergraph_CoordSystems_ICoordSystem_ChangeGUID.htm)

method should be called to assign a new globally unique identifier to
the clone [CoordSystem](T_Intergraph_CoordSystems_CoordSystem.htm).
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
[CoordSystem Class](T_Intergraph_CoordSystems_CoordSystem.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LSTD7273E51_5}](M_Intergraph_CoordSystems_ICoordSystem_ChangeGUID.htm)

ChangeGUID[]{#LSTD7273E51_6}
:::

::: seeAlsoStyle
[ICopyable[]{#LSTD7273E51_7}](M_Intergraph_CoordSystems_ICopyable_1_CopyInto.htm)

T[]{#LSTD7273E51_8}

[]{#LSTD7273E51_9}

CopyInto(T)
:::
:::::::
:::::::::::::::::::::::::::
::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
