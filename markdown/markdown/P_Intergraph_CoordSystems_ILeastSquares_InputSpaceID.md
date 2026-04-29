::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  ILeastSquares[]{#LSTBD94FA7_0}
  InputSpaceID Property

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Sets or returns the reference space identifier of points on input when
they are being transformed from the reference space of System 1 to the
reference space of System 2.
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
int InputSpaceID { get; set; }
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Property InputSpaceID As Integer
    Get
    Set
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
property int InputSpaceID {
    int get ();
    void set (int value);
}
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
abstract InputSpaceID : int with get, set
```
:::
:::::::::
:::::::::::::::

#### Property Value {#property-value .subHeading}

Type: [Int32](https://docs.microsoft.com/dotnet/api/system.int32){target="_blank"}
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
[InputSpaceID]{.selflink},
[OutputPointType](P_Intergraph_CoordSystems_ILeastSquares_OutputPointType.htm),
and
[OutputSpaceID](P_Intergraph_CoordSystems_ILeastSquares_OutputSpaceID.htm)
properties must all be defined in order to use the
[IsTransformationValid(CSPointConstants, Int32, CSPointConstants,
Int32)](M_Intergraph_CoordSystems_ILinkableTransformation_IsTransformationValid.htm),
[TransformPoint(CSPointConstants, Int32, CSPointConstants, Int32,
Double[]{#LSTBD94FA7_1}](M_Intergraph_CoordSystems_ILinkableTransformation_TransformPoint.htm)

, Double[]{#LSTBD94FA7_2}

, Double[]{#LSTBD94FA7_3}

), and [TransformPoints(CSPointConstants, Int32, CSPointConstants,
Int32,
[]{#LSTBD94FA7_4}](M_Intergraph_CoordSystems_ILinkableTransformation_TransformPoints.htm)

Double[]{#LSTBD94FA7_5}

[]{#LSTBD94FA7_6}

) methods.

The **InputSpaceID** property value must be greater than zero.

The values used to define the [InputSpaceID]{.selflink} and
[OutputSpaceID](P_Intergraph_CoordSystems_ILeastSquares_OutputSpaceID.htm)
properties are typically the values that are intended to be used for the
**inputSpaceID** and **outputSpaceID** parameters of the
[IsTransformationValid(CSPointConstants, Int32, CSPointConstants,
Int32)](M_Intergraph_CoordSystems_ILinkableTransformation_IsTransformationValid.htm),
[TransformPoint(CSPointConstants, Int32, CSPointConstants, Int32,
Double[]{#LSTBD94FA7_7}](M_Intergraph_CoordSystems_ILinkableTransformation_TransformPoint.htm)

, Double[]{#LSTBD94FA7_8}

, Double[]{#LSTBD94FA7_9}

), and [TransformPoints(CSPointConstants, Int32, CSPointConstants,
Int32,
[]{#LSTBD94FA7_10}](M_Intergraph_CoordSystems_ILinkableTransformation_TransformPoints.htm)

Double[]{#LSTBD94FA7_11}

[]{#LSTBD94FA7_12}

) methods implemented by the same object implementing this
[ILeastSquares](T_Intergraph_CoordSystems_ILeastSquares.htm) interface.
When a least-squares-derived transformation is used to transform between
similar point types across different reference spaces (as might
typically occur with raster or digitizer board registration, where one
transforms from \"storage coordinates\" of the raster or digitizer board
to \"storage coordinates\" of the application workspace), then the two
space IDs are different. When a least-squares-derived transformation is
used to transform between different point types (as might occur if
registration is used to simulate projection mapping equations), then the
two space IDs are identical.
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
[ILeastSquares Interface](T_Intergraph_CoordSystems_ILeastSquares.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::

::: seeAlsoStyle
[ILeastSquares[]{#LSTBD94FA7_13}](P_Intergraph_CoordSystems_ILeastSquares_InputPointType.htm)

InputPointType
:::

::: seeAlsoStyle
[ILeastSquares[]{#LSTBD94FA7_14}](P_Intergraph_CoordSystems_ILeastSquares_OutputPointType.htm)

OutputPointType
:::

::: seeAlsoStyle
[ILeastSquares[]{#LSTBD94FA7_15}](P_Intergraph_CoordSystems_ILeastSquares_OutputSpaceID.htm)

OutputSpaceID
:::
::::::::
::::::::::::::::::::::::::::
:::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
