::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::: pageBody
::::::::: {#TopicContent .topicContent}
+-----------------------------------------------------------------------+
| # DatumTransformation Methods                                         |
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
+-----------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+-----------------------+
|                                                                                         | Name                                                                                                                                                                          | Description           |
+=========================================================================================+===============================================================================================================================================================================+=======================+
| ![Explicit interface                                                                    | [ICopyable[]{#LST1BDA8A56_0}](M_Intergraph_CoordSystems_DatumTransformation_Intergraph_CoordSystems_ICopyable%7BIntergraph_CoordSystems_IDatumTransformation%7D_CopyInto.htm) | ::: summary           |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                               | Copies the properties |
| method](../icons/privmethod.gif "Private method")                                       | IDatumTransformation[]{#LST1BDA8A56_1}                                                                                                                                        | of the implementing   |
|                                                                                         |                                                                                                                                                                               | object into another   |
|                                                                                         | []{#LST1BDA8A56_2}                                                                                                                                                            | instance of the same  |
|                                                                                         |                                                                                                                                                                               | type object. The      |
|                                                                                         | CopyInto                                                                                                                                                                      | object receiving the  |
|                                                                                         |                                                                                                                                                                               | copied                |
|                                                                                         |                                                                                                                                                                               | characteristics must  |
|                                                                                         |                                                                                                                                                                               | exist before calling  |
|                                                                                         |                                                                                                                                                                               | the **CopyInto**      |
|                                                                                         |                                                                                                                                                                               | method.               |
|                                                                                         |                                                                                                                                                                               | :::                   |
+-----------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+-----------------------+
| ![Explicit interface                                                                    | [ILinkableTransformation[]{#LST1BDA8A56_3}](M_Intergraph_CoordSystems_DatumTransformation_Intergraph_CoordSystems_ILinkableTransformation_IsTransformationValid.htm)          | ::: summary           |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                               | Validates whether a   |
| method](../icons/privmethod.gif "Private method")                                       | IsTransformationValid                                                                                                                                                         | proposed              |
|                                                                                         |                                                                                                                                                                               | transformation can be |
|                                                                                         |                                                                                                                                                                               | performed by the      |
|                                                                                         |                                                                                                                                                                               | given interface       |
|                                                                                         |                                                                                                                                                                               | implementation. If    |
|                                                                                         |                                                                                                                                                                               | the transformation is |
|                                                                                         |                                                                                                                                                                               | possible, this method |
|                                                                                         |                                                                                                                                                                               | returns               |
|                                                                                         |                                                                                                                                                                               | [true]{.code};        |
|                                                                                         |                                                                                                                                                                               | otherwise it returns  |
|                                                                                         |                                                                                                                                                                               | [false]{.code}.       |
|                                                                                         |                                                                                                                                                                               | :::                   |
+-----------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+-----------------------+
| ![Explicit interface                                                                    | [ILinkableTransformation[]{#LST1BDA8A56_4}](M_Intergraph_CoordSystems_DatumTransformation_Intergraph_CoordSystems_ILinkableTransformation_TransformPoint.htm)                 | ::: summary           |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                               | Transforms a single   |
| method](../icons/privmethod.gif "Private method")                                       | TransformPoint                                                                                                                                                                | point between         |
|                                                                                         |                                                                                                                                                                               | different reference   |
|                                                                                         |                                                                                                                                                                               | spaces according to   |
|                                                                                         |                                                                                                                                                                               | the capabilities of   |
|                                                                                         |                                                                                                                                                                               | the given interface   |
|                                                                                         |                                                                                                                                                                               | implementation and    |
|                                                                                         |                                                                                                                                                                               | the method\'s         |
|                                                                                         |                                                                                                                                                                               | parameters.           |
|                                                                                         |                                                                                                                                                                               | :::                   |
+-----------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+-----------------------+
| ![Explicit interface                                                                    | [ILinkableTransformation[]{#LST1BDA8A56_5}](M_Intergraph_CoordSystems_DatumTransformation_Intergraph_CoordSystems_ILinkableTransformation_TransformPoints.htm)                | ::: summary           |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                               | Transforms            |
| method](../icons/privmethod.gif "Private method")                                       | TransformPoints                                                                                                                                                               | coordinates between   |
|                                                                                         |                                                                                                                                                                               | different reference   |
|                                                                                         |                                                                                                                                                                               | spaces according to   |
|                                                                                         |                                                                                                                                                                               | the capabilities of   |
|                                                                                         |                                                                                                                                                                               | the given interface   |
|                                                                                         |                                                                                                                                                                               | implementation and    |
|                                                                                         |                                                                                                                                                                               | the method\'s         |
|                                                                                         |                                                                                                                                                                               | parameters.           |
|                                                                                         |                                                                                                                                                                               | :::                   |
+-----------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+-----------------------+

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
[DatumTransformation
Class](T_Intergraph_CoordSystems_DatumTransformation.htm)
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
