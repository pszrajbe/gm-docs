::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::::::::::::::::::: pageBody
::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  IDatumTransformation[]{#LSTD30EC280_0}
  Direction Property

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Sets or returns the direction of the forward datum transformation
equations with regard to space identification numbers. The property
defines how the
[DatumTransformation](T_Intergraph_CoordSystems_DatumTransformation.htm)\'s
[TransformPoint(CSPointConstants, Int32, CSPointConstants, Int32,
Double[]{#LSTD30EC280_1}](M_Intergraph_CoordSystems_ILinkableTransformation_TransformPoint.htm)

, Double[]{#LSTD30EC280_2}

, Double[]{#LSTD30EC280_3}

) and [TransformPoints(CSPointConstants, Int32, CSPointConstants, Int32,
[]{#LSTD30EC280_4}](M_Intergraph_CoordSystems_ILinkableTransformation_TransformPoints.htm)

Double[]{#LSTD30EC280_5}

[]{#LSTD30EC280_6}

) methods interpret the relative order of the input and output space ID
parameters given to those methods: Whether the forward datum
transformation equations transform from the lower space ID number to the
higher space ID number or vice versa.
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
CSDatumTransformationDirectionConstants Direction { get; set; }
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Property Direction As CSDatumTransformationDirectionConstants
    Get
    Set
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
property CSDatumTransformationDirectionConstants Direction {
    CSDatumTransformationDirectionConstants get ();
    void set (CSDatumTransformationDirectionConstants value);
}
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
abstract Direction : CSDatumTransformationDirectionConstants with get, set
```
:::
:::::::::
:::::::::::::::

#### Property Value {#property-value .subHeading}

Type: [CSDatumTransformationDirectionConstants](T_Intergraph_CoordSystems_CSDatumTransformationDirectionConstants.htm)
::::::::::::::::

::: {#seeAlsoSection .collapsibleAreaRegion}
[![](../icons/SectionExpanded.png){#ID2RBToggle .collapseToggle}See
Also]{.collapsibleRegionTitle onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::::::: {#ID2RBSection .collapsibleSection}
#### Reference {#reference .subHeading}

::: seeAlsoStyle
[IDatumTransformation
Interface](T_Intergraph_CoordSystems_IDatumTransformation.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::

::: seeAlsoStyle
[ILinkableTransformation[]{#LSTD30EC280_7}](M_Intergraph_CoordSystems_ILinkableTransformation_TransformPoint.htm)

TransformPoint(CSPointConstants, Int32, CSPointConstants, Int32,
Double[]{#LSTD30EC280_8}

, Double[]{#LSTD30EC280_9}

, Double[]{#LSTD30EC280_10}

)
:::

::: seeAlsoStyle
[ILinkableTransformation[]{#LSTD30EC280_11}](M_Intergraph_CoordSystems_ILinkableTransformation_TransformPoints.htm)

TransformPoints(CSPointConstants, Int32, CSPointConstants, Int32,
[]{#LSTD30EC280_12}

Double[]{#LSTD30EC280_13}

[]{#LSTD30EC280_14}

)
:::
:::::::
:::::::::::::::::::::::::
::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
