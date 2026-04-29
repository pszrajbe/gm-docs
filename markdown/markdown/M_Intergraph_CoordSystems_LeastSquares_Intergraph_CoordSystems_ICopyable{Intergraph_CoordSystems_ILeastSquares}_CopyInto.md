::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::::::::::::::::: pageBody
::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  LeastSquares[]{#LSTDAD70C03_0}
  ICopyable[]{#LSTDAD70C03_1}
  ILeastSquares[]{#LSTDAD70C03_2}
  []{#LSTDAD70C03_3}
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
void ICopyable<ILeastSquares>.CopyInto(
    ILeastSquares destination
)
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Private Sub CopyInto ( 
    destination As ILeastSquares
) Implements ICopyable(Of ILeastSquares).CopyInto
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private:
virtual void CopyInto(
    ILeastSquares^ destination
) sealed = ICopyable<ILeastSquares^>::CopyInto
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private abstract CopyInto : 
        destination : ILeastSquares -> unit 
private override CopyInto : 
        destination : ILeastSquares -> unit 
```
:::
:::::::::
:::::::::::::::

#### Parameters {#parameters .subHeading}

[destination]{.parameter}
:   Type: [Intergraph.CoordSystems[]{#LSTDAD70C03_4}](T_Intergraph_CoordSystems_ILeastSquares.htm)
    ILeastSquares\
    An interface on the destination object receiving the copied
    characteristics.

#### Implements {#implements .subHeading}

[ICopyable[]{#LSTDAD70C03_5}](M_Intergraph_CoordSystems_ICopyable_1_CopyInto.htm)

T[]{#LSTDAD70C03_6}

[]{#LSTDAD70C03_7}

CopyInto(T)\
::::::::::::::::

::: {#seeAlsoSection .collapsibleAreaRegion}
[![](../icons/SectionExpanded.png){#ID2RBToggle .collapseToggle}See
Also]{.collapsibleRegionTitle onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::::: {#ID2RBSection .collapsibleSection}
#### Reference {#reference .subHeading}

::: seeAlsoStyle
[LeastSquares Class](T_Intergraph_CoordSystems_LeastSquares.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::
:::::
:::::::::::::::::::::::
::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
