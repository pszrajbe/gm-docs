::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  DatumTransformation[]{#LST58FC760E_0}
  IDatumTransformation[]{#LST58FC760E_1}
  SecondDegreePolynomial Property

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Returns the
[ISecondDegreePolynomial](T_Intergraph_CoordSystems_ISecondDegreePolynomial.htm)
interface used by the given
[IDatumTransformation](T_Intergraph_CoordSystems_IDatumTransformation.htm)
interface to define parameters specific to the Second Degree Polynomial
geodetic datum transformation models. This property is valid only if the
[ModelTypeValue](P_Intergraph_CoordSystems_IDatumTransformation_ModelTypeValue.htm)
property has the value [csdt2ndDegConformalPolynomial]{.code} or
[csdt2ndDegGeneralPolynomial]{.code}.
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
ISecondDegreePolynomial IDatumTransformation.SecondDegreePolynomial { get; }
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Private ReadOnly Property SecondDegreePolynomial As ISecondDegreePolynomial
    Implements IDatumTransformation.SecondDegreePolynomial
    Get
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private:
virtual property ISecondDegreePolynomial^ SecondDegreePolynomial {
    ISecondDegreePolynomial^ get () sealed = IDatumTransformation::SecondDegreePolynomial::get;
}
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private abstract SecondDegreePolynomial : ISecondDegreePolynomial with get
private override SecondDegreePolynomial : ISecondDegreePolynomial with get
```
:::
:::::::::
:::::::::::::::

#### Property Value {#property-value .subHeading}

Type: [ISecondDegreePolynomial](T_Intergraph_CoordSystems_ISecondDegreePolynomial.htm)

#### Implements {#implements .subHeading}

[IDatumTransformation[]{#LST58FC760E_2}](P_Intergraph_CoordSystems_IDatumTransformation_SecondDegreePolynomial.htm)

SecondDegreePolynomial\
::::::::::::::::

::: {#seeAlsoSection .collapsibleAreaRegion}
[![](../icons/SectionExpanded.png){#ID2RBToggle .collapseToggle}See
Also]{.collapsibleRegionTitle onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

:::::::::::: {#ID2RBSection .collapsibleSection}
#### Reference {#reference .subHeading}

::: seeAlsoStyle
[DatumTransformation
Class](T_Intergraph_CoordSystems_DatumTransformation.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::

::: seeAlsoStyle
[ISecondDegreePolynomial[]{#LST58FC760E_3}](P_Intergraph_CoordSystems_ISecondDegreePolynomial_Coefficients.htm)

Coefficients
:::

::: seeAlsoStyle
[ISecondDegreePolynomial[]{#LST58FC760E_4}](P_Intergraph_CoordSystems_ISecondDegreePolynomial_ForwardInputSpaceXofOrigin.htm)

ForwardInputSpaceXofOrigin
:::

::: seeAlsoStyle
[ISecondDegreePolynomial[]{#LST58FC760E_5}](P_Intergraph_CoordSystems_ISecondDegreePolynomial_ForwardInputSpaceYofOrigin.htm)

ForwardInputSpaceYofOrigin
:::

::: seeAlsoStyle
[ISecondDegreePolynomial[]{#LST58FC760E_6}](P_Intergraph_CoordSystems_ISecondDegreePolynomial_ModelForwardInputUnitID.htm)

ModelForwardInputUnitID
:::

::: seeAlsoStyle
[ISecondDegreePolynomial[]{#LST58FC760E_7}](P_Intergraph_CoordSystems_ISecondDegreePolynomial_ModelForwardOutputUnitID.htm)

ModelForwardOutputUnitID
:::

::: seeAlsoStyle
[ISecondDegreePolynomial[]{#LST58FC760E_8}](P_Intergraph_CoordSystems_ISecondDegreePolynomial_XNormalizationFactor.htm)

XNormalizationFactor
:::

::: seeAlsoStyle
[ISecondDegreePolynomial[]{#LST58FC760E_9}](P_Intergraph_CoordSystems_ISecondDegreePolynomial_YNormalizationFactor.htm)

YNormalizationFactor
:::
::::::::::::
::::::::::::::::::::::::::::::
:::::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
