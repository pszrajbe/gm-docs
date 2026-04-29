::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::: pageBody
::::::::: {#TopicContent .topicContent}
+-----------------------------------------------------------------------+
| # LeastSquares Methods                                                |
+-----------------------------------------------------------------------+

[]{.introStyle}

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID0RBToggle
.collapseToggle}Explicit Interface Implementations]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID0RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID0RB', event)"
tabindex="0"}
:::

::: {#ID0RBSection .collapsibleSection}
+-----------------------------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------+---------------------------------------------------------------------------+
|                                                                                         | Name                                                                                                                                                            | Description                                                               |
+=========================================================================================+=================================================================================================================================================================+===========================================================================+
| ![Explicit interface                                                                    | [ICopyable[]{#LSTDBC24DFA_0}](M_Intergraph_CoordSystems_LeastSquares_Intergraph_CoordSystems_ICopyable%7BIntergraph_CoordSystems_ILeastSquares%7D_CopyInto.htm) | ::: summary                                                               |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                 | Copies the properties of the implementing object into another instance of |
| method](../icons/privmethod.gif "Private method")                                       | ILeastSquares[]{#LSTDBC24DFA_1}                                                                                                                                 | the same type object. The object receiving the copied characteristics     |
|                                                                                         |                                                                                                                                                                 | must exist before calling the **CopyInto** method.                        |
|                                                                                         | []{#LSTDBC24DFA_2}                                                                                                                                              | :::                                                                       |
|                                                                                         |                                                                                                                                                                 |                                                                           |
|                                                                                         | CopyInto                                                                                                                                                        |                                                                           |
+-----------------------------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------+---------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [ILeastSquares[]{#LSTDBC24DFA_3}](M_Intergraph_CoordSystems_LeastSquares_Intergraph_CoordSystems_ILeastSquares_CalculateTransformation.htm)                     | ::: summary                                                               |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                 | Validates the current configuration and then applies least squares        |
| method](../icons/privmethod.gif "Private method")                                       | CalculateTransformation                                                                                                                                         | mathematics as specified to produce a transformation between system 1 and |
|                                                                                         |                                                                                                                                                                 | system 2, using the control-point type                                    |
|                                                                                         |                                                                                                                                                                 | [Observations](P_Intergraph_CoordSystems_ILeastSquares_Observations.htm). |
|                                                                                         |                                                                                                                                                                 | Statistics regarding the transformation are also calculated.              |
|                                                                                         |                                                                                                                                                                 | :::                                                                       |
+-----------------------------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------+---------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [ILeastSquares[]{#LSTDBC24DFA_4}](M_Intergraph_CoordSystems_LeastSquares_Intergraph_CoordSystems_ILeastSquares_CreateObservation.htm)                           | ::: summary                                                               |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                 | Creates a new observation within the                                      |
| method](../icons/privmethod.gif "Private method")                                       | CreateObservation                                                                                                                                               | [Observations](P_Intergraph_CoordSystems_ILeastSquares_Observations.htm)  |
|                                                                                         |                                                                                                                                                                 | list and returns its                                                      |
|                                                                                         |                                                                                                                                                                 | [IObservation](T_Intergraph_CoordSystems_IObservation.htm) interface to   |
|                                                                                         |                                                                                                                                                                 | the caller.                                                               |
|                                                                                         |                                                                                                                                                                 | :::                                                                       |
+-----------------------------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------+---------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [ILinkableTransformation[]{#LSTDBC24DFA_5}](M_Intergraph_CoordSystems_LeastSquares_Intergraph_CoordSystems_ILinkableTransformation_IsTransformationValid.htm)   | ::: summary                                                               |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                 | Validates whether a proposed transformation can be performed by the given |
| method](../icons/privmethod.gif "Private method")                                       | IsTransformationValid                                                                                                                                           | interface implementation. If the transformation is possible, this method  |
|                                                                                         |                                                                                                                                                                 | returns [true]{.code}; otherwise it returns [false]{.code}.               |
|                                                                                         |                                                                                                                                                                 | :::                                                                       |
+-----------------------------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------+---------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [ILinkableTransformation[]{#LSTDBC24DFA_6}](M_Intergraph_CoordSystems_LeastSquares_Intergraph_CoordSystems_ILinkableTransformation_TransformPoint.htm)          | ::: summary                                                               |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                 | Transforms a single point between different reference spaces according to |
| method](../icons/privmethod.gif "Private method")                                       | TransformPoint                                                                                                                                                  | the capabilities of the given interface implementation and the method\'s  |
|                                                                                         |                                                                                                                                                                 | parameters.                                                               |
|                                                                                         |                                                                                                                                                                 | :::                                                                       |
+-----------------------------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------+---------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [ILinkableTransformation[]{#LSTDBC24DFA_7}](M_Intergraph_CoordSystems_LeastSquares_Intergraph_CoordSystems_ILinkableTransformation_TransformPoints.htm)         | ::: summary                                                               |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                 | Transforms coordinates between different reference spaces according to    |
| method](../icons/privmethod.gif "Private method")                                       | TransformPoints                                                                                                                                                 | the capabilities of the given interface implementation and the method\'s  |
|                                                                                         |                                                                                                                                                                 | parameters.                                                               |
|                                                                                         |                                                                                                                                                                 | :::                                                                       |
+-----------------------------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------+---------------------------------------------------------------------------+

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
[LeastSquares Class](T_Intergraph_CoordSystems_LeastSquares.htm)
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
