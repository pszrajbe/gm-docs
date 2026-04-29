::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::::::::::::::::::::: pageBody
::::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  IObservation[]{#LSTEDB75FAD_0}
  Type Property

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Sets or returns the option controlling whether the observation point
pair represents a control point pair that is used by the owning
[ILeastSquares](T_Intergraph_CoordSystems_ILeastSquares.htm) interface
to calculate the transformation, or a check point pair that may be used
to validate the transformation by the statistics regarding the point
pair.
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
LeastSquaresObservationConstants Type { get; set; }
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Property Type As LeastSquaresObservationConstants
    Get
    Set
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
property LeastSquaresObservationConstants Type {
    LeastSquaresObservationConstants get ();
    void set (LeastSquaresObservationConstants value);
}
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
abstract Type : LeastSquaresObservationConstants with get, set
```
:::
:::::::::
:::::::::::::::

#### Property Value {#property-value .subHeading}

Type: [LeastSquaresObservationConstants](T_Intergraph_CoordSystems_LeastSquaresObservationConstants.htm)
::::::::::::::::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
Changing the observation from [cslsoControlPoint]{.code} to
[cslsoCheckPoint]{.code} type reduces the number of control points
available for calculation of the transformation, possibly requiring the
addition of one or more control points in order to have the number
required by the given transformation model.

Changing the value of the **Type** property causes the owning
[ILeastSquares](T_Intergraph_CoordSystems_ILeastSquares.htm) interface
to mark itself as needing to recalculate the transformation. When the
[ILeastSquares](T_Intergraph_CoordSystems_ILeastSquares.htm) interface
is in this need-to-calculate state, users cannot obtain statistics (such
as residual data) or transform points until the situation has been
rectified by calling its
[CalculateTransformation[]{#LSTEDB75FAD_1}](M_Intergraph_CoordSystems_ILeastSquares_CalculateTransformation.htm)

method.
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
[IObservation Interface](T_Intergraph_CoordSystems_IObservation.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::

::: seeAlsoStyle
[ILeastSquares[]{#LSTEDB75FAD_2}](P_Intergraph_CoordSystems_ILeastSquares_CheckPointCount.htm)

CheckPointCount
:::

::: seeAlsoStyle
[ILeastSquares[]{#LSTEDB75FAD_3}](P_Intergraph_CoordSystems_ILeastSquares_ControlPointCount.htm)

ControlPointCount
:::
:::::::
:::::::::::::::::::::::::::
::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
