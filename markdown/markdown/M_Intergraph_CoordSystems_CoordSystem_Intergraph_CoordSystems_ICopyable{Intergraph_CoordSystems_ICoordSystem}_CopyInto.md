::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::::::::::::::::::::: pageBody
::::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  CoordSystem[]{#LSTE8A6F060_0}
  ICopyable[]{#LSTE8A6F060_1}
  ICoordSystem[]{#LSTE8A6F060_2}
  []{#LSTE8A6F060_3}
  CopyInto Method

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Copies the properties of the implementing object into another instance
of the same type object. The object receiving the copied characteristics
must exist before calling the **CopyInto** method.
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
void ICopyable<ICoordSystem>.CopyInto(
    ICoordSystem destination
)
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Private Sub CopyInto ( 
    destination As ICoordSystem
) Implements ICopyable(Of ICoordSystem).CopyInto
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private:
virtual void CopyInto(
    ICoordSystem^ destination
) sealed = ICopyable<ICoordSystem^>::CopyInto
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private abstract CopyInto : 
        destination : ICoordSystem -> unit 
private override CopyInto : 
        destination : ICoordSystem -> unit 
```
:::
:::::::::
:::::::::::::::

#### Parameters {#parameters .subHeading}

[destination]{.parameter}
:   Type: [Intergraph.CoordSystems[]{#LSTE8A6F060_4}](T_Intergraph_CoordSystems_ICoordSystem.htm)
    ICoordSystem\
    An interface on the destination object receiving the copied
    characteristics.

#### Implements {#implements .subHeading}

[ICopyable[]{#LSTE8A6F060_5}](M_Intergraph_CoordSystems_ICopyable_1_CopyInto.htm)

T[]{#LSTE8A6F060_6}

[]{#LSTE8A6F060_7}

CopyInto(T)\
::::::::::::::::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
Upon return, the destination coordinate system\'s definition is
identical to that of its source. If the user subsequently changes the
destination coordinate system\'s parameters in any way (including
parameters reached through its
[IRefSpaceMgr](T_Intergraph_CoordSystems_IRefSpaceMgr.htm) interface and
that interface\'s associated interfaces) then its
[ChangeGUID[]{#LSTE8A6F060_8}](M_Intergraph_CoordSystems_ICoordSystem_ChangeGUID.htm)

method should be called to assign a new globally unique identifier to
the destination
[CoordSystem](T_Intergraph_CoordSystems_CoordSystem.htm).

The **CopyInto** method is the proper way to modify the base
[CoordSystem](T_Intergraph_CoordSystems_CoordSystem.htm) object
contained within a
[CoordSystemsMgr](T_Intergraph_CoordSystems_CoordSystemsMgr.htm).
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
[ICoordSystem[]{#LSTE8A6F060_9}](M_Intergraph_CoordSystems_ICoordSystem_ChangeGUID.htm)

ChangeGUID[]{#LSTE8A6F060_10}
:::

::: seeAlsoStyle
[ICloneable[]{#LSTE8A6F060_11}](https://docs.microsoft.com/dotnet/api/system.icloneable.clone#system-icloneable-clone){target="_blank"}

Clone[]{#LSTE8A6F060_12}
:::
:::::::
:::::::::::::::::::::::::::
::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
