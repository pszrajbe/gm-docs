::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  LeastSquares[]{#LST9CCD90FA_0}
  ILeastSquares[]{#LST9CCD90FA_1}
  InputPointType Property

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Sets or returns the point type of points on input when they are being
transformed from the reference space of System 1 to the reference space
of System 2.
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
CSPointConstants ILeastSquares.InputPointType { get; set; }
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Private Property InputPointType As CSPointConstants
    Implements ILeastSquares.InputPointType
    Get
    Set
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private:
virtual property CSPointConstants InputPointType {
    CSPointConstants get () sealed = ILeastSquares::InputPointType::get;
    void set (CSPointConstants value) sealed = ILeastSquares::InputPointType::set;
}
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private abstract InputPointType : CSPointConstants with get, set
private override InputPointType : CSPointConstants with get, set
```
:::
:::::::::
:::::::::::::::

#### Property Value {#property-value .subHeading}

Type: [CSPointConstants](T_Intergraph_CoordSystems_CSPointConstants.htm)

#### Implements {#implements .subHeading}

[ILeastSquares[]{#LST9CCD90FA_2}](P_Intergraph_CoordSystems_ILeastSquares_InputPointType.htm)

InputPointType\
::::::::::::::::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
The
[InputPointType](P_Intergraph_CoordSystems_ILeastSquares_InputPointType.htm),
[InputSpaceID](P_Intergraph_CoordSystems_ILeastSquares_InputSpaceID.htm),
[OutputPointType](P_Intergraph_CoordSystems_ILeastSquares_OutputPointType.htm),
and
[OutputSpaceID](P_Intergraph_CoordSystems_ILeastSquares_OutputSpaceID.htm)
properties must all be defined in order to use the
[IsTransformationValid(CSPointConstants, Int32, CSPointConstants,
Int32)](M_Intergraph_CoordSystems_ILinkableTransformation_IsTransformationValid.htm),
[TransformPoint(CSPointConstants, Int32, CSPointConstants, Int32,
Double[]{#LST9CCD90FA_3}](M_Intergraph_CoordSystems_ILinkableTransformation_TransformPoint.htm)

, Double[]{#LST9CCD90FA_4}

, Double[]{#LST9CCD90FA_5}

), and [TransformPoints(CSPointConstants, Int32, CSPointConstants,
Int32,
[]{#LST9CCD90FA_6}](M_Intergraph_CoordSystems_ILinkableTransformation_TransformPoints.htm)

Double[]{#LST9CCD90FA_7}

[]{#LST9CCD90FA_8}

) methods.
:::

::: {#seeAlsoSection .collapsibleAreaRegion}
[![](../icons/SectionExpanded.png){#ID3RBToggle .collapseToggle}See
Also]{.collapsibleRegionTitle onclick="SectionExpandCollapse('ID3RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID3RB', event)"
tabindex="0"}
:::

:::::::: {#ID3RBSection .collapsibleSection}
#### Reference {#reference .subHeading}

::: seeAlsoStyle
[LeastSquares Class](T_Intergraph_CoordSystems_LeastSquares.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::

::: seeAlsoStyle
[ILeastSquares[]{#LST9CCD90FA_9}](P_Intergraph_CoordSystems_ILeastSquares_InputSpaceID.htm)

InputSpaceID
:::

::: seeAlsoStyle
[ILeastSquares[]{#LST9CCD90FA_10}](P_Intergraph_CoordSystems_ILeastSquares_OutputPointType.htm)

OutputPointType
:::

::: seeAlsoStyle
[ILeastSquares[]{#LST9CCD90FA_11}](P_Intergraph_CoordSystems_ILeastSquares_OutputSpaceID.htm)

OutputSpaceID
:::
::::::::
::::::::::::::::::::::::::::
:::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
