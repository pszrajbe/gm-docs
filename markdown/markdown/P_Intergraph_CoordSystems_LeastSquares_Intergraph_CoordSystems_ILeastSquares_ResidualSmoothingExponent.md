::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  LeastSquares[]{#LST2501ABCD_0}
  ILeastSquares[]{#LST2501ABCD_1}
  ResidualSmoothingExponent Property

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Sets or returns the exponent used in the residual smoothing algorithm
that may optionally be applied during point transformations (during
calls to the [TransformPoint(CSPointConstants, Int32, CSPointConstants,
Int32,
Double[]{#LST2501ABCD_2}](M_Intergraph_CoordSystems_ILinkableTransformation_TransformPoint.htm)

, Double[]{#LST2501ABCD_3}

, Double[]{#LST2501ABCD_4}

) and [TransformPoints(CSPointConstants, Int32, CSPointConstants, Int32,
[]{#LST2501ABCD_5}](M_Intergraph_CoordSystems_ILinkableTransformation_TransformPoints.htm)

Double[]{#LST2501ABCD_6}

[]{#LST2501ABCD_7}

) methods).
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
double ILeastSquares.ResidualSmoothingExponent { get; set; }
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Private Property ResidualSmoothingExponent As Double
    Implements ILeastSquares.ResidualSmoothingExponent
    Get
    Set
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private:
virtual property double ResidualSmoothingExponent {
    double get () sealed = ILeastSquares::ResidualSmoothingExponent::get;
    void set (double value) sealed = ILeastSquares::ResidualSmoothingExponent::set;
}
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private abstract ResidualSmoothingExponent : float with get, set
private override ResidualSmoothingExponent : float with get, set
```
:::
:::::::::
:::::::::::::::

#### Property Value {#property-value .subHeading}

Type: [Double](https://docs.microsoft.com/dotnet/api/system.double){target="_blank"}

#### Implements {#implements .subHeading}

[ILeastSquares[]{#LST2501ABCD_8}](P_Intergraph_CoordSystems_ILeastSquares_ResidualSmoothingExponent.htm)

ResidualSmoothingExponent\
::::::::::::::::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
Residual smoothing is applied to a point after it has been transformed
by the transformation derived by the
[CalculateTransformation[]{#LST2501ABCD_9}](M_Intergraph_CoordSystems_ILeastSquares_CalculateTransformation.htm)

method.

The algorithm involves interpolation of the residual field. For a given
point following transformation by the least-squares-derived
transformation, an interpolated residual is then added to the point, in
effect adjusting for the discrepancies between the original control
points and the least-squares-adjusted control points. More
descriptively, points close to least-squares-adjusted control points are
\"pulled\" towards the corresponding original control points, with
adjusted control points being transformed onto the corresponding
original control points exactly.

The effect of the exponent in the residual smoothing algorithm is to
control the rate of decrease of influence of a control point on a
transformed point, as the transformed point moves away from the control
point. The larger the exponent, the greater the decrease of influence as
the point moves away. Stated differently, as the exponent increases, the
effect of a nearby control point (as opposed to a further-away control
point) upon a transformed point increases. The nearby point exerts a
stronger pull on the transformed point.
:::

::: {#seeAlsoSection .collapsibleAreaRegion}
[![](../icons/SectionExpanded.png){#ID3RBToggle .collapseToggle}See
Also]{.collapsibleRegionTitle onclick="SectionExpandCollapse('ID3RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID3RB', event)"
tabindex="0"}
:::

:::::: {#ID3RBSection .collapsibleSection}
#### Reference {#reference .subHeading}

::: seeAlsoStyle
[LeastSquares Class](T_Intergraph_CoordSystems_LeastSquares.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::

::: seeAlsoStyle
[ILeastSquares[]{#LST2501ABCD_10}](P_Intergraph_CoordSystems_ILeastSquares_ApplyResidualSmoothing.htm)

ApplyResidualSmoothing
:::
::::::
::::::::::::::::::::::::::
:::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
