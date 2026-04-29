::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::::::::::::::::::: pageBody
::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  UnitAndFormatSpec[]{#LST9A3B9AC8_0}
  ICopyable[]{#LST9A3B9AC8_1}
  IUnitAndFormatSpec[]{#LST9A3B9AC8_2}
  []{#LST9A3B9AC8_3}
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
void ICopyable<IUnitAndFormatSpec>.CopyInto(
    IUnitAndFormatSpec destination
)
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Private Sub CopyInto ( 
    destination As IUnitAndFormatSpec
) Implements ICopyable(Of IUnitAndFormatSpec).CopyInto
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private:
virtual void CopyInto(
    IUnitAndFormatSpec^ destination
) sealed = ICopyable<IUnitAndFormatSpec^>::CopyInto
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private abstract CopyInto : 
        destination : IUnitAndFormatSpec -> unit 
private override CopyInto : 
        destination : IUnitAndFormatSpec -> unit 
```
:::
:::::::::
:::::::::::::::

#### Parameters {#parameters .subHeading}

[destination]{.parameter}
:   Type: [Intergraph.CoordSystems[]{#LST9A3B9AC8_4}](T_Intergraph_CoordSystems_IUnitAndFormatSpec.htm)
    IUnitAndFormatSpec\
    An interface on the destination object receiving the copied
    characteristics.

#### Implements {#implements .subHeading}

[ICopyable[]{#LST9A3B9AC8_5}](M_Intergraph_CoordSystems_ICopyable_1_CopyInto.htm)

T[]{#LST9A3B9AC8_6}

[]{#LST9A3B9AC8_7}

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
Either the source or destination
[UnitAndFormatSpec](T_Intergraph_CoordSystems_UnitAndFormatSpec.htm)
object may be a stand-alone object or a
[UnitAndFormatSpec](T_Intergraph_CoordSystems_UnitAndFormatSpec.htm)
contained within a
[CoordSystem](T_Intergraph_CoordSystems_CoordSystem.htm).
:::

::: {#seeAlsoSection .collapsibleAreaRegion}
[![](../icons/SectionExpanded.png){#ID3RBToggle .collapseToggle}See
Also]{.collapsibleRegionTitle onclick="SectionExpandCollapse('ID3RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID3RB', event)"
tabindex="0"}
:::

::::: {#ID3RBSection .collapsibleSection}
#### Reference {#reference .subHeading}

::: seeAlsoStyle
[UnitAndFormatSpec
Class](T_Intergraph_CoordSystems_UnitAndFormatSpec.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::
:::::
:::::::::::::::::::::::::
::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
