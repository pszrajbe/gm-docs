::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  ISecondDegreePolynomial[]{#LST4C856BD_0}
  ModelForwardOutputUnitID Property

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Sets or returns the forward output unit for the
[ISecondDegreePolynomial](T_Intergraph_CoordSystems_ISecondDegreePolynomial.htm)
interface. Values are
[UnitConstants](T_Intergraph_CoordSystems_UnitConstants.htm) cast to int
or int values in the case of user-defined units.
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
int ModelForwardOutputUnitID { get; set; }
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Property ModelForwardOutputUnitID As Integer
    Get
    Set
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
property int ModelForwardOutputUnitID {
    int get ();
    void set (int value);
}
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
abstract ModelForwardOutputUnitID : int with get, set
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
When parameters for a particular Second Degree Polynomial datum
transformation are published, they define a transformation between
projection coordinates that are in a particular unit. The
**ModelForwardOutputUnitID** specifies the units for the projection
coordinates of the output system.

When the datum transformation model is set to the Second Degree
Polynomial model, the [TransformPoint(CSPointConstants, Int32,
CSPointConstants, Int32,
Double[]{#LST4C856BD_1}](M_Intergraph_CoordSystems_ILinkableTransformation_TransformPoint.htm)

, Double[]{#LST4C856BD_2}

, Double[]{#LST4C856BD_3}

) and [TransformPoints(CSPointConstants, Int32, CSPointConstants, Int32,
[]{#LST4C856BD_4}](M_Intergraph_CoordSystems_ILinkableTransformation_TransformPoints.htm)

Double[]{#LST4C856BD_5}

[]{#LST4C856BD_6}

) methods require the input and output point types to be
[cspENU]{.code}, [cspENO]{.code}, or [cspENG]{.code} (projection
coordinates) in meters.

During point transformation, these points are converted from meters to
the input unit (specified by the
[ModelForwardInputUnitID](P_Intergraph_CoordSystems_ISecondDegreePolynomial_ModelForwardInputUnitID.htm))
before the Second Degree Polynomial is applied, then converted from this
output unit (**ModelForwardOutputUnitID**) back to meters.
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
[ISecondDegreePolynomial
Interface](T_Intergraph_CoordSystems_ISecondDegreePolynomial.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::

::: seeAlsoStyle
[ISecondDegreePolynomial[]{#LST4C856BD_7}](P_Intergraph_CoordSystems_ISecondDegreePolynomial_ModelForwardInputUnitID.htm)

ModelForwardInputUnitID
:::
::::::
::::::::::::::::::::::::::
:::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
