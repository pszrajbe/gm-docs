::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::: {#TopicContent .topicContent}
+-----------------------------------------------------------------------+
| # ILinearModelResidual Interface                                      |
+-----------------------------------------------------------------------+

[]{.introStyle}

::: summary
The [ILinearModelResidual]{.selflink} interface returns the residual
statistics for its owning
[IObservation](T_Intergraph_CoordSystems_IObservation.htm) when a linear
model was used to calculate the least squares transformation.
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
public interface ILinearModelResidual
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Public Interface ILinearModelResidual
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
public interface class ILinearModelResidual
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
type ILinearModelResidual =  interface end
```
:::
:::::::::
:::::::::::::::
::::::::::::::::

The [ILinearModelResidual]{.selflink} type exposes the following
members.

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Properties]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
+-------------------------------------------------------+-----------------------------------------------------------------------------------------+-----------------------+
|                                                       | Name                                                                                    | Description           |
+=======================================================+=========================================================================================+=======================+
| ![Public                                              | [Norm](P_Intergraph_CoordSystems_ILinearModelResidual_Norm.htm)                         | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                         | Returns the residual  |
|                                                       |                                                                                         | norm, computed from   |
|                                                       |                                                                                         | the residuals in X,   |
|                                                       |                                                                                         | Y, and, if the model  |
|                                                       |                                                                                         | is three-dimensional, |
|                                                       |                                                                                         | Z.                    |
|                                                       |                                                                                         | :::                   |
+-------------------------------------------------------+-----------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [StandardizedNorm](P_Intergraph_CoordSystems_ILinearModelResidual_StandardizedNorm.htm) | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                         | Returns the norm of   |
|                                                       |                                                                                         | the standardized      |
|                                                       |                                                                                         | residuals, computed   |
|                                                       |                                                                                         | from the standardized |
|                                                       |                                                                                         | residuals in X, Y,    |
|                                                       |                                                                                         | and, if the model is  |
|                                                       |                                                                                         | three-dimensional, Z. |
|                                                       |                                                                                         | :::                   |
+-------------------------------------------------------+-----------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [StandardizedX](P_Intergraph_CoordSystems_ILinearModelResidual_StandardizedX.htm)       | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                         | Returns the           |
|                                                       |                                                                                         | standardized X        |
|                                                       |                                                                                         | coordinate residual.  |
|                                                       |                                                                                         | :::                   |
+-------------------------------------------------------+-----------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [StandardizedY](P_Intergraph_CoordSystems_ILinearModelResidual_StandardizedY.htm)       | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                         | Returns the           |
|                                                       |                                                                                         | standardized Y        |
|                                                       |                                                                                         | coordinate residual.  |
|                                                       |                                                                                         | :::                   |
+-------------------------------------------------------+-----------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [StandardizedZ](P_Intergraph_CoordSystems_ILinearModelResidual_StandardizedZ.htm)       | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                         | Returns the           |
|                                                       |                                                                                         | standardized Z        |
|                                                       |                                                                                         | coordinate residual.  |
|                                                       |                                                                                         | :::                   |
+-------------------------------------------------------+-----------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [X](P_Intergraph_CoordSystems_ILinearModelResidual_X.htm)                               | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                         | Returns the X         |
|                                                       |                                                                                         | coordinate residual.  |
|                                                       |                                                                                         | :::                   |
+-------------------------------------------------------+-----------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [Y](P_Intergraph_CoordSystems_ILinearModelResidual_Y.htm)                               | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                         | Returns the Y         |
|                                                       |                                                                                         | coordinate residual.  |
|                                                       |                                                                                         | :::                   |
+-------------------------------------------------------+-----------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [Z](P_Intergraph_CoordSystems_ILinearModelResidual_Z.htm)                               | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                         | Returns the Z         |
|                                                       |                                                                                         | coordinate residual.  |
|                                                       |                                                                                         | :::                   |
+-------------------------------------------------------+-----------------------------------------------------------------------------------------+-----------------------+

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
The [ILinearModelResidual]{.selflink} interface is available only when
the owning [ILeastSquares](T_Intergraph_CoordSystems_ILeastSquares.htm)
interface is defined to have a linear model type (the
[ILeastSquares](T_Intergraph_CoordSystems_ILeastSquares.htm)
interface\'s
[IsLinear](P_Intergraph_CoordSystems_ILeastSquares_IsLinear.htm)
property returns [true]{.code}) and its
[CalculateTransformation[]{#LSTA2459474_0}](M_Intergraph_CoordSystems_ILeastSquares_CalculateTransformation.htm)

method has been called.

With linear models, the mathematical assumption is made that system 1
observations are fixed. Thus, in the process of calculating the
transformation, adjustment to observations can be performed on only
system 2 coordinates, and residuals are measured with respect to system
2 observations.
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
