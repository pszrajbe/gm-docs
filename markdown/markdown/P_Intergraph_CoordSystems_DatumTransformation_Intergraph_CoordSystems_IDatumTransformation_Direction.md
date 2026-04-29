::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::::::::::::::::::: pageBody
::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  DatumTransformation[]{#LST32CD7D3C_0}
  IDatumTransformation[]{#LST32CD7D3C_1}
  Direction Property

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Sets or returns the direction of the forward datum transformation
equations with regard to space identification numbers. The property
defines how the
[DatumTransformation](T_Intergraph_CoordSystems_DatumTransformation.htm)\'s
[TransformPoint(CSPointConstants, Int32, CSPointConstants, Int32,
Double[]{#LST32CD7D3C_2}](M_Intergraph_CoordSystems_ILinkableTransformation_TransformPoint.htm)

, Double[]{#LST32CD7D3C_3}

, Double[]{#LST32CD7D3C_4}

) and [TransformPoints(CSPointConstants, Int32, CSPointConstants, Int32,
[]{#LST32CD7D3C_5}](M_Intergraph_CoordSystems_ILinkableTransformation_TransformPoints.htm)

Double[]{#LST32CD7D3C_6}

[]{#LST32CD7D3C_7}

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
CSDatumTransformationDirectionConstants IDatumTransformation.Direction { get; set; }
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Private Property Direction As CSDatumTransformationDirectionConstants
    Implements IDatumTransformation.Direction
    Get
    Set
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private:
virtual property CSDatumTransformationDirectionConstants Direction {
    CSDatumTransformationDirectionConstants get () sealed = IDatumTransformation::Direction::get;
    void set (CSDatumTransformationDirectionConstants value) sealed = IDatumTransformation::Direction::set;
}
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private abstract Direction : CSDatumTransformationDirectionConstants with get, set
private override Direction : CSDatumTransformationDirectionConstants with get, set
```
:::
:::::::::
:::::::::::::::

#### Property Value {#property-value .subHeading}

Type: [CSDatumTransformationDirectionConstants](T_Intergraph_CoordSystems_CSDatumTransformationDirectionConstants.htm)

#### Implements {#implements .subHeading}

[IDatumTransformation[]{#LST32CD7D3C_8}](P_Intergraph_CoordSystems_IDatumTransformation_Direction.htm)

Direction\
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
[DatumTransformation
Class](T_Intergraph_CoordSystems_DatumTransformation.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::

::: seeAlsoStyle
[ILinkableTransformation[]{#LST32CD7D3C_9}](M_Intergraph_CoordSystems_ILinkableTransformation_TransformPoint.htm)

TransformPoint(CSPointConstants, Int32, CSPointConstants, Int32,
Double[]{#LST32CD7D3C_10}

, Double[]{#LST32CD7D3C_11}

, Double[]{#LST32CD7D3C_12}

)
:::

::: seeAlsoStyle
[ILinkableTransformation[]{#LST32CD7D3C_13}](M_Intergraph_CoordSystems_ILinkableTransformation_TransformPoints.htm)

TransformPoints(CSPointConstants, Int32, CSPointConstants, Int32,
[]{#LST32CD7D3C_14}

Double[]{#LST32CD7D3C_15}

[]{#LST32CD7D3C_16}

)
:::
:::::::
:::::::::::::::::::::::::
::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
