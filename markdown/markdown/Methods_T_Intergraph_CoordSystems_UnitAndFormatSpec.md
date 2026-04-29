::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::: pageBody
::::::::: {#TopicContent .topicContent}
+-----------------------------------------------------------------------+
| # UnitAndFormatSpec Methods                                           |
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
+-----------------------------------------------------------------------------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------+-----------------------+
|                                                                                         | Name                                                                                                                                                                      | Description           |
+=========================================================================================+===========================================================================================================================================================================+=======================+
| ![Explicit interface                                                                    | [ICopyable[]{#LSTD37BD1CD_0}](M_Intergraph_CoordSystems_UnitAndFormatSpec_Intergraph_CoordSystems_ICopyable%7BIntergraph_CoordSystems_IUnitAndFormatSpec%7D_CopyInto.htm) | ::: summary           |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                           | Copies the properties |
| method](../icons/privmethod.gif "Private method")                                       | IUnitAndFormatSpec[]{#LSTD37BD1CD_1}                                                                                                                                      | of the implementing   |
|                                                                                         |                                                                                                                                                                           | object into another   |
|                                                                                         | []{#LSTD37BD1CD_2}                                                                                                                                                        | instance of the same  |
|                                                                                         |                                                                                                                                                                           | type object. The      |
|                                                                                         | CopyInto                                                                                                                                                                  | object receiving the  |
|                                                                                         |                                                                                                                                                                           | copied                |
|                                                                                         |                                                                                                                                                                           | characteristics must  |
|                                                                                         |                                                                                                                                                                           | exist before calling  |
|                                                                                         |                                                                                                                                                                           | the **CopyInto**      |
|                                                                                         |                                                                                                                                                                           | method.               |
|                                                                                         |                                                                                                                                                                           | :::                   |
+-----------------------------------------------------------------------------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------+-----------------------+
| ![Explicit interface                                                                    | [IUnitAndFormatSpec[]{#LSTD37BD1CD_3}](M_Intergraph_CoordSystems_UnitAndFormatSpec_Intergraph_CoordSystems_IUnitAndFormatSpec_FormatPointString.htm)                      | ::: summary           |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                           | Formats a specified   |
| method](../icons/privmethod.gif "Private method")                                       | FormatPointString                                                                                                                                                         | point to produce a    |
|                                                                                         |                                                                                                                                                                           | point string. This    |
|                                                                                         |                                                                                                                                                                           | point string is       |
|                                                                                         |                                                                                                                                                                           | expressed in the      |
|                                                                                         |                                                                                                                                                                           | correct unit type(s)  |
|                                                                                         |                                                                                                                                                                           | for the given point   |
|                                                                                         |                                                                                                                                                                           | type.                 |
|                                                                                         |                                                                                                                                                                           | :::                   |
+-----------------------------------------------------------------------------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------+-----------------------+
| ![Explicit interface                                                                    | [IUnitAndFormatSpec[]{#LSTD37BD1CD_4}](M_Intergraph_CoordSystems_UnitAndFormatSpec_Intergraph_CoordSystems_IUnitAndFormatSpec_FormatValueString.htm)                      | ::: summary           |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                           | Formats the given     |
| method](../icons/privmethod.gif "Private method")                                       | FormatValueString                                                                                                                                                         | value to produce a    |
|                                                                                         |                                                                                                                                                                           | value string. This    |
|                                                                                         |                                                                                                                                                                           | value string is       |
|                                                                                         |                                                                                                                                                                           | expressed in the      |
|                                                                                         |                                                                                                                                                                           | correct unit type for |
|                                                                                         |                                                                                                                                                                           | the given value type. |
|                                                                                         |                                                                                                                                                                           | :::                   |
+-----------------------------------------------------------------------------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------+-----------------------+
| ![Explicit interface                                                                    | [IUnitAndFormatSpec[]{#LSTD37BD1CD_5}](M_Intergraph_CoordSystems_UnitAndFormatSpec_Intergraph_CoordSystems_IUnitAndFormatSpec_GetPointDescription.htm)                    | ::: summary           |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                           | Builds a point        |
| method](../icons/privmethod.gif "Private method")                                       | GetPointDescription                                                                                                                                                       | description string    |
|                                                                                         |                                                                                                                                                                           | describing the units  |
|                                                                                         |                                                                                                                                                                           | and format            |
|                                                                                         |                                                                                                                                                                           | specification of a    |
|                                                                                         |                                                                                                                                                                           | particular point      |
|                                                                                         |                                                                                                                                                                           | type.                 |
|                                                                                         |                                                                                                                                                                           | :::                   |
+-----------------------------------------------------------------------------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------+-----------------------+
| ![Explicit interface                                                                    | [IUnitAndFormatSpec[]{#LSTD37BD1CD_6}](M_Intergraph_CoordSystems_UnitAndFormatSpec_Intergraph_CoordSystems_IUnitAndFormatSpec_ParsePointString.htm)                       | ::: summary           |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                           | Parses the given      |
| method](../icons/privmethod.gif "Private method")                                       | ParsePointString                                                                                                                                                          | point string to       |
|                                                                                         |                                                                                                                                                                           | produce a point in    |
|                                                                                         |                                                                                                                                                                           | computational base    |
|                                                                                         |                                                                                                                                                                           | units. This method    |
|                                                                                         |                                                                                                                                                                           | assumes that the      |
|                                                                                         |                                                                                                                                                                           | point string is       |
|                                                                                         |                                                                                                                                                                           | expressed in the      |
|                                                                                         |                                                                                                                                                                           | correct unit type(s)  |
|                                                                                         |                                                                                                                                                                           | for the given point   |
|                                                                                         |                                                                                                                                                                           | type.                 |
|                                                                                         |                                                                                                                                                                           | :::                   |
+-----------------------------------------------------------------------------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------+-----------------------+
| ![Explicit interface                                                                    | [IUnitAndFormatSpec[]{#LSTD37BD1CD_7}](M_Intergraph_CoordSystems_UnitAndFormatSpec_Intergraph_CoordSystems_IUnitAndFormatSpec_ParseValueString.htm)                       | ::: summary           |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                           | Parses the given      |
| method](../icons/privmethod.gif "Private method")                                       | ParseValueString                                                                                                                                                          | value string to       |
|                                                                                         |                                                                                                                                                                           | produce a             |
|                                                                                         |                                                                                                                                                                           | computational base    |
|                                                                                         |                                                                                                                                                                           | value. This method    |
|                                                                                         |                                                                                                                                                                           | assumes that the      |
|                                                                                         |                                                                                                                                                                           | value string is       |
|                                                                                         |                                                                                                                                                                           | expressed in the      |
|                                                                                         |                                                                                                                                                                           | correct unit type for |
|                                                                                         |                                                                                                                                                                           | the type returned.    |
|                                                                                         |                                                                                                                                                                           | :::                   |
+-----------------------------------------------------------------------------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------+-----------------------+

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
[UnitAndFormatSpec
Class](T_Intergraph_CoordSystems_UnitAndFormatSpec.htm)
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
