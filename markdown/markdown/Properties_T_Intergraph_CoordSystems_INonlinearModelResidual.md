::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::: pageBody
::::::::: {#TopicContent .topicContent}
+-----------------------------------------------------------------------+
| # INonlinearModelResidual Properties                                  |
+-----------------------------------------------------------------------+

[]{.introStyle}

The
[INonlinearModelResidual](T_Intergraph_CoordSystems_INonlinearModelResidual.htm)
type exposes the following members.

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID0RBToggle
.collapseToggle}Properties]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID0RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID0RB', event)"
tabindex="0"}
:::

::: {#ID0RBSection .collapsibleSection}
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

::: {#seeAlsoSection .collapsibleAreaRegion}
[![](../icons/SectionExpanded.png){#ID1RBToggle .collapseToggle}See
Also]{.collapsibleRegionTitle onclick="SectionExpandCollapse('ID1RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID1RB', event)"
tabindex="0"}
:::

::::: {#ID1RBSection .collapsibleSection}
#### Reference {#reference .subHeading}

::: seeAlsoStyle
[INonlinearModelResidual
Interface](T_Intergraph_CoordSystems_INonlinearModelResidual.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::
:::::
:::::::::
::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
