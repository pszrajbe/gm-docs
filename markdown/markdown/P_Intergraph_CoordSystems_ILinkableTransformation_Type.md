::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  ILinkableTransformation[]{#LST8B74E619_0}
  Type Property

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Returns the type of transformations provided by the given implementation
of the interface (for example, datum transformations, coordinate system
transformations, least-squares-derived transformations, etc.).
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
CSTransformLinkConstants Type { get; }
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
ReadOnly Property Type As CSTransformLinkConstants
    Get
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
property CSTransformLinkConstants Type {
    CSTransformLinkConstants get ();
}
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
abstract Type : CSTransformLinkConstants with get
```
:::
:::::::::
:::::::::::::::

#### Property Value {#property-value .subHeading}

Type: [CSTransformLinkConstants](T_Intergraph_CoordSystems_CSTransformLinkConstants.htm)
::::::::::::::::

::: {#seeAlsoSection .collapsibleAreaRegion}
[![](../icons/SectionExpanded.png){#ID2RBToggle .collapseToggle}See
Also]{.collapsibleRegionTitle onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

:::::::: {#ID2RBSection .collapsibleSection}
#### Reference {#reference .subHeading}

::: seeAlsoStyle
[ILinkableTransformation
Interface](T_Intergraph_CoordSystems_ILinkableTransformation.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::

::: seeAlsoStyle
[ILinkableTransformation[]{#LST8B74E619_1}](M_Intergraph_CoordSystems_ILinkableTransformation_IsTransformationValid.htm)

IsTransformationValid(CSPointConstants, Int32, CSPointConstants, Int32)
:::

::: seeAlsoStyle
[ILinkableTransformation[]{#LST8B74E619_2}](M_Intergraph_CoordSystems_ILinkableTransformation_TransformPoint.htm)

TransformPoint(CSPointConstants, Int32, CSPointConstants, Int32,
Double[]{#LST8B74E619_3}

, Double[]{#LST8B74E619_4}

, Double[]{#LST8B74E619_5}

)
:::

::: seeAlsoStyle
[ILinkableTransformation[]{#LST8B74E619_6}](M_Intergraph_CoordSystems_ILinkableTransformation_TransformPoints.htm)

TransformPoints(CSPointConstants, Int32, CSPointConstants, Int32,
[]{#LST8B74E619_7}

Double[]{#LST8B74E619_8}

[]{#LST8B74E619_9}

)
:::
::::::::
::::::::::::::::::::::::::
:::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
