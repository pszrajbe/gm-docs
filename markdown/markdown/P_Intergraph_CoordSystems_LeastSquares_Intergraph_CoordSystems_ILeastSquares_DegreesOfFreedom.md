::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::::::::::::::::::::: pageBody
::::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  LeastSquares[]{#LST156BBB86_0}
  ILeastSquares[]{#LST156BBB86_1}
  DegreesOfFreedom Property

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Returns a statistic regarding the calculated transformation that is a
measure of the redundancy of the transformation solution. For a
transformation that is not rank-deficient, the **DegreesOfFreedom** may
be defined as the dimension of the model (2 or 3) multiplied by the
difference between the number of control points used and the minimum
number of control points required by the model. For a rank-deficient
transformation, the **DegreesOfFreedom** is modified by the amount of
the deficiency.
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
int ILeastSquares.DegreesOfFreedom { get; }
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Private ReadOnly Property DegreesOfFreedom As Integer
    Implements ILeastSquares.DegreesOfFreedom
    Get
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private:
virtual property int DegreesOfFreedom {
    int get () sealed = ILeastSquares::DegreesOfFreedom::get;
}
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private abstract DegreesOfFreedom : int with get
private override DegreesOfFreedom : int with get
```
:::
:::::::::
:::::::::::::::

#### Property Value {#property-value .subHeading}

Type: [Int32](https://docs.microsoft.com/dotnet/api/system.int32){target="_blank"}

#### Implements {#implements .subHeading}

[ILeastSquares[]{#LST156BBB86_2}](P_Intergraph_CoordSystems_ILeastSquares_DegreesOfFreedom.htm)

DegreesOfFreedom\
::::::::::::::::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
The dimension of the transformation model may be determined by the
[Is3d](P_Intergraph_CoordSystems_ILeastSquares_Is3d.htm) property. The
minimum number of control points required is returned by the
[NumberControlPointsNeeded](P_Intergraph_CoordSystems_ILeastSquares_NumberControlPointsNeeded.htm)
property. Rank deficiency is reported as an exception by the
[CalculateTransformation[]{#LST156BBB86_3}](M_Intergraph_CoordSystems_ILeastSquares_CalculateTransformation.htm)

method, and may usually be geometrically interpreted as control points
that are so close as to appear identical in terms of the solution,
points which are colinear and thus cannot influence the solution, and so
forth.

This property cannot be accessed when the
[ILeastSquares](T_Intergraph_CoordSystems_ILeastSquares.htm) interface
has been put into a state that necessitates recalculation of the
transformation. Actions that can cause this need for recalculation of
the transformation include changing the
[ILeastSquares](T_Intergraph_CoordSystems_ILeastSquares.htm)
interface\'s
[ModelTypeString](P_Intergraph_CoordSystems_ILeastSquares_ModelTypeString.htm),
[ModelTypeValue](P_Intergraph_CoordSystems_ILeastSquares_ModelTypeValue.htm),
[Degree](P_Intergraph_CoordSystems_ILeastSquares_Degree.htm),
[ConstraintsUsage](P_Intergraph_CoordSystems_ILeastSquares_ConstraintsUsage.htm),
or
[WeightsUsage](P_Intergraph_CoordSystems_ILeastSquares_WeightsUsage.htm)
properties, adding a new
[IObservation](T_Intergraph_CoordSystems_IObservation.htm) to the
[Observations](P_Intergraph_CoordSystems_ILeastSquares_Observations.htm)
list, deleting a control point type
[IObservation](T_Intergraph_CoordSystems_IObservation.htm), changing the
properties of an
[IObservation](T_Intergraph_CoordSystems_IObservation.htm) (except for
[Name](P_Intergraph_CoordSystems_IObservation_Name.htm) or
[Description](P_Intergraph_CoordSystems_IObservation_Description.htm)),
or, while the
[ConstraintsUsage](P_Intergraph_CoordSystems_ILeastSquares_ConstraintsUsage.htm)
property is [true]{.code}, adding or deleting a constrain in the
[SingleParamConstraintDictionary](P_Intergraph_CoordSystems_ILeastSquares_SingleParamConstraintDictionary.htm),
or changing a constraint value.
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
[LeastSquares Class](T_Intergraph_CoordSystems_LeastSquares.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::

::: seeAlsoStyle
[ILeastSquares[]{#LST156BBB86_4}](P_Intergraph_CoordSystems_ILeastSquares_Is3d.htm)

Is3d
:::

::: seeAlsoStyle
[ILeastSquares[]{#LST156BBB86_5}](P_Intergraph_CoordSystems_ILeastSquares_NumberControlPointsNeeded.htm)

NumberControlPointsNeeded
:::
:::::::
:::::::::::::::::::::::::::
::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
