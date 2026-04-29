::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::: {#TopicContent .topicContent}
+-----------------------------------------------------------------------+
| # ISecondDegreePolynomial Interface                                   |
+-----------------------------------------------------------------------+

[]{.introStyle}

::: summary
The [ISecondDegreePolynomial]{.selflink} interface defines parameters
for the Second Degree Conformal Polynomial and Second Degree (General)
Polynomial datum transformation models. These models define polynomial
transformations between projection coordinates of systems on two
different datums.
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
public interface ISecondDegreePolynomial
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Public Interface ISecondDegreePolynomial
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
public interface class ISecondDegreePolynomial
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
type ISecondDegreePolynomial =  interface end
```
:::
:::::::::
:::::::::::::::
::::::::::::::::

The [ISecondDegreePolynomial]{.selflink} type exposes the following
members.

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Properties]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
+-------------------------------------------------------+----------------------------------------------------------------------------------------------------------------+--------------------------------------------------------------+
|                                                       | Name                                                                                                           | Description                                                  |
+=======================================================+================================================================================================================+==============================================================+
| ![Public                                              | [Coefficients](P_Intergraph_CoordSystems_ISecondDegreePolynomial_Coefficients.htm)                             | ::: summary                                                  |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                | Sets or returns the array of polynomial coefficients used by |
|                                                       |                                                                                                                | the [ISecondDegreePolynomial]{.selflink} interface. This is  |
|                                                       |                                                                                                                | a singly-dimensioned array of double precision values.       |
|                                                       |                                                                                                                | :::                                                          |
+-------------------------------------------------------+----------------------------------------------------------------------------------------------------------------+--------------------------------------------------------------+
| ![Public                                              | [ForwardInputSpaceXofOrigin](P_Intergraph_CoordSystems_ISecondDegreePolynomial_ForwardInputSpaceXofOrigin.htm) | ::: summary                                                  |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                | Sets or returns the X origin of the forward input datum for  |
|                                                       |                                                                                                                | the [ISecondDegreePolynomial]{.selflink} interface. This     |
|                                                       |                                                                                                                | value is expressed in terms of the model forward input unit. |
|                                                       |                                                                                                                | :::                                                          |
+-------------------------------------------------------+----------------------------------------------------------------------------------------------------------------+--------------------------------------------------------------+
| ![Public                                              | [ForwardInputSpaceYofOrigin](P_Intergraph_CoordSystems_ISecondDegreePolynomial_ForwardInputSpaceYofOrigin.htm) | ::: summary                                                  |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                | Sets or returns the Y origin of the forward input datum for  |
|                                                       |                                                                                                                | the [ISecondDegreePolynomial]{.selflink} interface. This     |
|                                                       |                                                                                                                | value is expressed in terms of the model forward input unit. |
|                                                       |                                                                                                                | :::                                                          |
+-------------------------------------------------------+----------------------------------------------------------------------------------------------------------------+--------------------------------------------------------------+
| ![Public                                              | [ModelForwardInputUnitID](P_Intergraph_CoordSystems_ISecondDegreePolynomial_ModelForwardInputUnitID.htm)       | ::: summary                                                  |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                | Sets or returns the forward input unit for the               |
|                                                       |                                                                                                                | [ISecondDegreePolynomial]{.selflink} interface. Values are   |
|                                                       |                                                                                                                | [UnitConstants](T_Intergraph_CoordSystems_UnitConstants.htm) |
|                                                       |                                                                                                                | cast to int or int values in the case of user-defined units. |
|                                                       |                                                                                                                | :::                                                          |
+-------------------------------------------------------+----------------------------------------------------------------------------------------------------------------+--------------------------------------------------------------+
| ![Public                                              | [ModelForwardOutputUnitID](P_Intergraph_CoordSystems_ISecondDegreePolynomial_ModelForwardOutputUnitID.htm)     | ::: summary                                                  |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                | Sets or returns the forward output unit for the              |
|                                                       |                                                                                                                | [ISecondDegreePolynomial]{.selflink} interface. Values are   |
|                                                       |                                                                                                                | [UnitConstants](T_Intergraph_CoordSystems_UnitConstants.htm) |
|                                                       |                                                                                                                | cast to int or int values in the case of user-defined units. |
|                                                       |                                                                                                                | :::                                                          |
+-------------------------------------------------------+----------------------------------------------------------------------------------------------------------------+--------------------------------------------------------------+
| ![Public                                              | [XNormalizationFactor](P_Intergraph_CoordSystems_ISecondDegreePolynomial_XNormalizationFactor.htm)             | ::: summary                                                  |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                | Sets or returns the scaling in X for the                     |
|                                                       |                                                                                                                | [ISecondDegreePolynomial]{.selflink} interface.              |
|                                                       |                                                                                                                | :::                                                          |
+-------------------------------------------------------+----------------------------------------------------------------------------------------------------------------+--------------------------------------------------------------+
| ![Public                                              | [YNormalizationFactor](P_Intergraph_CoordSystems_ISecondDegreePolynomial_YNormalizationFactor.htm)             | ::: summary                                                  |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                | Sets or returns the scaling in Y for the                     |
|                                                       |                                                                                                                | [ISecondDegreePolynomial]{.selflink} interface.              |
|                                                       |                                                                                                                | :::                                                          |
+-------------------------------------------------------+----------------------------------------------------------------------------------------------------------------+--------------------------------------------------------------+

[Top](#PageHeader)
:::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID3RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID3RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID3RB', event)"
tabindex="0"}
:::

::: {#ID3RBSection .collapsibleSection}
Both second degree polynomial datum transformation models require that
parameters be defined for the X and Y coordinates of the origin in the
input projected system, normalization (scale) factors for X and Y
coordinates, and the units in which the parameters are defined. The
Second Degree Conformal Polynomial requires an array of six polynomial
coefficients. The Second Degree (General) Polynomial requires an array
of twelve polynomial coefficients.

First degree conformal or general polynomial models may be achieved by
setting appropriate coefficients to zero. A Helmert transformation may
be achieved using a first degree conformal polynomial. An Affine
transformation may be achieved using a first degree general polynomial.

Equations:

Second Degree Conformal Polynomial

![equation cs_00000039.gif](/./images/CS_00000039.gif)

![equation cs_00000040.gif](/./images/CS_00000040.gif)

Second Degree (General) Polynomial

![equation cs_00000041.gif](/./images/CS_00000041.gif)

![equation cs_00000042.gif](/./images/CS_00000042.gif)

where

![equation cs_00000043.gif](/./images/CS_00000043.gif)

![equation cs_00000044.gif](/./images/CS_00000044.gif)

![equation cs_00000045.gif](/./images/CS_00000045.gif)

![equation cs_00000046.gif](/./images/CS_00000046.gif)

![equation cs_00000047.gif](/./images/CS_00000047.gif)

![equation cs_00000048.gif](/./images/CS_00000048.gif)

![equation cs_00000049.gif](/./images/CS_00000049.gif)

![equation cs_00000050.gif](/./images/CS_00000050.gif)

![equation cs_00000051.gif](/./images/CS_00000051.gif)

![equation cs_00000052.gif](/./images/CS_00000052.gif)

An [ISecondDegreePolynomial]{.selflink} interface reference is always
obtained from the
[IDatumTransformation](T_Intergraph_CoordSystems_IDatumTransformation.htm)
interface\'s
[SecondDegreePolynomial](P_Intergraph_CoordSystems_IDatumTransformation_SecondDegreePolynomial.htm)
property.
:::

::: {#seeAlsoSection .collapsibleAreaRegion}
[![](../icons/SectionExpanded.png){#ID4RBToggle .collapseToggle}See
Also]{.collapsibleRegionTitle onclick="SectionExpandCollapse('ID4RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID4RB', event)"
tabindex="0"}
:::

:::: {#ID4RBSection .collapsibleSection}
#### Reference {#reference .subHeading}

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::
::::
::::::::::::::::::::::::::
:::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
