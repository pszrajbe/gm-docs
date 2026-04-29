::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::: {#TopicContent .topicContent}
+-----------------------------------------------------------------------+
| # INonlinearModelResidual Interface                                   |
+-----------------------------------------------------------------------+

[]{.introStyle}

::: summary
The [INonlinearModelResidual]{.selflink} interface returns the residual
statistics for its owning
[IObservation](T_Intergraph_CoordSystems_IObservation.htm) when a
nonlinear model was used to calculate the least squares transformation.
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
public interface INonlinearModelResidual
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Public Interface INonlinearModelResidual
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
public interface class INonlinearModelResidual
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
type INonlinearModelResidual =  interface end
```
:::
:::::::::
:::::::::::::::
::::::::::::::::

The [INonlinearModelResidual]{.selflink} type exposes the following
members.

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Properties]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
+-------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------+-----------------------+
|                                                       | Name                                                                                                               | Description           |
+=======================================================+====================================================================================================================+=======================+
| ![Public                                              | [Sys2MinusTransformedSys1Norm](P_Intergraph_CoordSystems_INonlinearModelResidual_Sys2MinusTransformedSys1Norm.htm) | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                    | Returns the system 2  |
|                                                       |                                                                                                                    | minus transformed     |
|                                                       |                                                                                                                    | system 1 residual     |
|                                                       |                                                                                                                    | norm, computed from   |
|                                                       |                                                                                                                    | the system 2 minus    |
|                                                       |                                                                                                                    | transformed system 1  |
|                                                       |                                                                                                                    | X, Y, and, if the     |
|                                                       |                                                                                                                    | model is              |
|                                                       |                                                                                                                    | three-dimensional, Z  |
|                                                       |                                                                                                                    | residual data.        |
|                                                       |                                                                                                                    | :::                   |
+-------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [Sys2MinusTransformedSys1X](P_Intergraph_CoordSystems_INonlinearModelResidual_Sys2MinusTransformedSys1X.htm)       | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                    | Returns the X         |
|                                                       |                                                                                                                    | coordinate residual   |
|                                                       |                                                                                                                    | computed as the       |
|                                                       |                                                                                                                    | difference between    |
|                                                       |                                                                                                                    | the X coordinate of   |
|                                                       |                                                                                                                    | the original          |
|                                                       |                                                                                                                    | observation in system |
|                                                       |                                                                                                                    | 2 and the X           |
|                                                       |                                                                                                                    | coordinate of the     |
|                                                       |                                                                                                                    | transformed           |
|                                                       |                                                                                                                    | observation from      |
|                                                       |                                                                                                                    | system 1.             |
|                                                       |                                                                                                                    | :::                   |
+-------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [Sys2MinusTransformedSys1Y](P_Intergraph_CoordSystems_INonlinearModelResidual_Sys2MinusTransformedSys1Y.htm)       | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                    | Returns the Y         |
|                                                       |                                                                                                                    | coordinate residual   |
|                                                       |                                                                                                                    | computed as the       |
|                                                       |                                                                                                                    | difference between    |
|                                                       |                                                                                                                    | the Y coordinate of   |
|                                                       |                                                                                                                    | the original          |
|                                                       |                                                                                                                    | observation in system |
|                                                       |                                                                                                                    | 2 and the Y           |
|                                                       |                                                                                                                    | coordinate of the     |
|                                                       |                                                                                                                    | transformed           |
|                                                       |                                                                                                                    | observation from      |
|                                                       |                                                                                                                    | system 1.             |
|                                                       |                                                                                                                    | :::                   |
+-------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [Sys2MinusTransformedSys1Z](P_Intergraph_CoordSystems_INonlinearModelResidual_Sys2MinusTransformedSys1Z.htm)       | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                    | Returns the Z         |
|                                                       |                                                                                                                    | coordinate residual   |
|                                                       |                                                                                                                    | computed as the       |
|                                                       |                                                                                                                    | difference between    |
|                                                       |                                                                                                                    | the Z coordinate of   |
|                                                       |                                                                                                                    | the original          |
|                                                       |                                                                                                                    | observation in system |
|                                                       |                                                                                                                    | 2 and the Z           |
|                                                       |                                                                                                                    | coordinate of the     |
|                                                       |                                                                                                                    | transformed           |
|                                                       |                                                                                                                    | observation from      |
|                                                       |                                                                                                                    | system 1.             |
|                                                       |                                                                                                                    | :::                   |
+-------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [System1Norm](P_Intergraph_CoordSystems_INonlinearModelResidual_System1Norm.htm)                                   | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                    | Returns the system 1  |
|                                                       |                                                                                                                    | residual norm,        |
|                                                       |                                                                                                                    | computed from the     |
|                                                       |                                                                                                                    | system 1 residuals in |
|                                                       |                                                                                                                    | X, Y, and, if the     |
|                                                       |                                                                                                                    | model is              |
|                                                       |                                                                                                                    | three-dimensional, Z. |
|                                                       |                                                                                                                    | :::                   |
+-------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [System1StandardizedNorm](P_Intergraph_CoordSystems_INonlinearModelResidual_System1StandardizedNorm.htm)           | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                    | Returns the system 1  |
|                                                       |                                                                                                                    | standardized residual |
|                                                       |                                                                                                                    | norm, computed from   |
|                                                       |                                                                                                                    | the system 1          |
|                                                       |                                                                                                                    | standardized          |
|                                                       |                                                                                                                    | residuals in X, Y,    |
|                                                       |                                                                                                                    | and, if the model is  |
|                                                       |                                                                                                                    | three-dimensional, Z. |
|                                                       |                                                                                                                    | :::                   |
+-------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [System1StandardizedX](P_Intergraph_CoordSystems_INonlinearModelResidual_System1StandardizedX.htm)                 | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                    | Returns the system 1  |
|                                                       |                                                                                                                    | standardized X        |
|                                                       |                                                                                                                    | coordinate residual.  |
|                                                       |                                                                                                                    | :::                   |
+-------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [System1StandardizedY](P_Intergraph_CoordSystems_INonlinearModelResidual_System1StandardizedY.htm)                 | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                    | Returns the system 1  |
|                                                       |                                                                                                                    | standardized Y        |
|                                                       |                                                                                                                    | coordinate residual.  |
|                                                       |                                                                                                                    | :::                   |
+-------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [System1StandardizedZ](P_Intergraph_CoordSystems_INonlinearModelResidual_System1StandardizedZ.htm)                 | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                    | Returns the system 1  |
|                                                       |                                                                                                                    | standardized Z        |
|                                                       |                                                                                                                    | coordinate residual.  |
|                                                       |                                                                                                                    | :::                   |
+-------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [System1X](P_Intergraph_CoordSystems_INonlinearModelResidual_System1X.htm)                                         | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                    | Returns the system 1  |
|                                                       |                                                                                                                    | X coordinate          |
|                                                       |                                                                                                                    | residual.             |
|                                                       |                                                                                                                    | :::                   |
+-------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [System1Y](P_Intergraph_CoordSystems_INonlinearModelResidual_System1Y.htm)                                         | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                    | Returns the system 1  |
|                                                       |                                                                                                                    | Y coordinate          |
|                                                       |                                                                                                                    | residual.             |
|                                                       |                                                                                                                    | :::                   |
+-------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [System1Z](P_Intergraph_CoordSystems_INonlinearModelResidual_System1Z.htm)                                         | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                    | Returns the system 1  |
|                                                       |                                                                                                                    | Z coordinate          |
|                                                       |                                                                                                                    | residual.             |
|                                                       |                                                                                                                    | :::                   |
+-------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [System2Norm](P_Intergraph_CoordSystems_INonlinearModelResidual_System2Norm.htm)                                   | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                    | Returns the system 2  |
|                                                       |                                                                                                                    | residual norm,        |
|                                                       |                                                                                                                    | computed from the     |
|                                                       |                                                                                                                    | system 2 residuals in |
|                                                       |                                                                                                                    | X, Y, and, if the     |
|                                                       |                                                                                                                    | model is              |
|                                                       |                                                                                                                    | three-dimensional, Z. |
|                                                       |                                                                                                                    | :::                   |
+-------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [System2StandardizedNorm](P_Intergraph_CoordSystems_INonlinearModelResidual_System2StandardizedNorm.htm)           | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                    | Returns the system 2  |
|                                                       |                                                                                                                    | standardized residual |
|                                                       |                                                                                                                    | norm, computed from   |
|                                                       |                                                                                                                    | the system 2          |
|                                                       |                                                                                                                    | standardized          |
|                                                       |                                                                                                                    | residuals in X, Y,    |
|                                                       |                                                                                                                    | and, if the model is  |
|                                                       |                                                                                                                    | three-dimensional, Z. |
|                                                       |                                                                                                                    | :::                   |
+-------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [System2StandardizedX](P_Intergraph_CoordSystems_INonlinearModelResidual_System2StandardizedX.htm)                 | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                    | Returns the system 2  |
|                                                       |                                                                                                                    | standardized X        |
|                                                       |                                                                                                                    | coordinate residual.  |
|                                                       |                                                                                                                    | :::                   |
+-------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [System2StandardizedY](P_Intergraph_CoordSystems_INonlinearModelResidual_System2StandardizedY.htm)                 | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                    | Returns the system 2  |
|                                                       |                                                                                                                    | standardized Y        |
|                                                       |                                                                                                                    | coordinate residual.  |
|                                                       |                                                                                                                    | :::                   |
+-------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [System2StandardizedZ](P_Intergraph_CoordSystems_INonlinearModelResidual_System2StandardizedZ.htm)                 | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                    | Returns the system 2  |
|                                                       |                                                                                                                    | standardized Z        |
|                                                       |                                                                                                                    | coordinate residual.  |
|                                                       |                                                                                                                    | :::                   |
+-------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [System2X](P_Intergraph_CoordSystems_INonlinearModelResidual_System2X.htm)                                         | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                    | Returns the system 2  |
|                                                       |                                                                                                                    | X coordinate          |
|                                                       |                                                                                                                    | residual.             |
|                                                       |                                                                                                                    | :::                   |
+-------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [System2Y](P_Intergraph_CoordSystems_INonlinearModelResidual_System2Y.htm)                                         | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                    | Returns the system 2  |
|                                                       |                                                                                                                    | Y coordinate          |
|                                                       |                                                                                                                    | residual.             |
|                                                       |                                                                                                                    | :::                   |
+-------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [System2Z](P_Intergraph_CoordSystems_INonlinearModelResidual_System2Z.htm)                                         | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                    | Returns the system 2  |
|                                                       |                                                                                                                    | Z coordinate          |
|                                                       |                                                                                                                    | residual.             |
|                                                       |                                                                                                                    | :::                   |
+-------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------+-----------------------+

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
The [INonlinearModelResidual]{.selflink} interface is available only
when the owning
[ILeastSquares](T_Intergraph_CoordSystems_ILeastSquares.htm) interface
is defined to have a nonlinear model type (the
[ILeastSquares](T_Intergraph_CoordSystems_ILeastSquares.htm)
interface\'s
[IsLinear](P_Intergraph_CoordSystems_ILeastSquares_IsLinear.htm)
property returns [false]{.code}) and its
[CalculateTransformation[]{#LSTF9303900_0}](M_Intergraph_CoordSystems_ILeastSquares_CalculateTransformation.htm)

method has been called.

With nonlinear models, the mathematical assumption is made that neither
system 1 nor system 2 observations are fixed. Thus, in the process of
calculating the transformation, adjustments to observations can be
performed on both system 1 and system 2 coordinates, and residuals may
be measured with respect to these adjustments on both systems.

The residuals calculated for system 2 minus transformed system 1
coordinates have no statistical meaning for nonlinear models (they
ignore system 1 adjustments). However, as these are commonly desired,
they are provided by the [INonlinearModelResidual]{.selflink} interface.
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
