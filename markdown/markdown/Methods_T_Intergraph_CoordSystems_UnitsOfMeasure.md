::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::: pageBody
::::::::: {#TopicContent .topicContent}
+-----------------------------------------------------------------------+
| # UnitsOfMeasure Methods                                              |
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
+-----------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------+----------------------------------------------------------------------------+
|                                                                                         | Name                                                                                                                                            | Description                                                                |
+=========================================================================================+=================================================================================================================================================+============================================================================+
| ![Explicit interface                                                                    | [IUnitsOfMeasure[]{#LST9E9CC4A2_0}](M_Intergraph_CoordSystems_UnitsOfMeasure_Intergraph_CoordSystems_IUnitsOfMeasure_AddUserDefinedUnit.htm)    | ::: summary                                                                |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                 | Defines a unit of measure that is not available in the set of predefined   |
| method](../icons/privmethod.gif "Private method")                                       | AddUserDefinedUnit                                                                                                                              | units. This method adds the new unit to a specified unit category (type).  |
|                                                                                         |                                                                                                                                                 | :::                                                                        |
+-----------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------+----------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IUnitsOfMeasure[]{#LST9E9CC4A2_1}](M_Intergraph_CoordSystems_UnitsOfMeasure_Intergraph_CoordSystems_IUnitsOfMeasure_ConvertUnitToUnit.htm)     | ::: summary                                                                |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                 | Converts a value from one unit of measure to another unit of measure, such |
| method](../icons/privmethod.gif "Private method")                                       | ConvertUnitToUnit                                                                                                                               | as feet to meters. This method requires as input the unit category         |
|                                                                                         |                                                                                                                                                 | (distance, area, volume, and so forth), the value to convert, and the      |
|                                                                                         |                                                                                                                                                 | input and output unit identification numbers (UnitIDs).                    |
|                                                                                         |                                                                                                                                                 | :::                                                                        |
+-----------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------+----------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IUnitsOfMeasure[]{#LST9E9CC4A2_2}](M_Intergraph_CoordSystems_UnitsOfMeasure_Intergraph_CoordSystems_IUnitsOfMeasure_DeleteUserDefinedUnit.htm) | ::: summary                                                                |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                 | Deletes a user-defined unit. A user-defined unit is a measurement unit     |
| method](../icons/privmethod.gif "Private method")                                       | DeleteUserDefinedUnit                                                                                                                           | created by the [AddUserDefinedUnit(UnitTypeConstants, String, Double,      |
|                                                                                         |                                                                                                                                                 | Double, String,                                                            |
|                                                                                         |                                                                                                                                                 | String)](M_Intergraph_CoordSystems_IUnitsOfMeasure_AddUserDefinedUnit.htm) |
|                                                                                         |                                                                                                                                                 | method.                                                                    |
|                                                                                         |                                                                                                                                                 | :::                                                                        |
+-----------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------+----------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IUnitsOfMeasure[]{#LST9E9CC4A2_3}](M_Intergraph_CoordSystems_UnitsOfMeasure_Intergraph_CoordSystems_IUnitsOfMeasure_GetCompBaseUnit.htm)       | ::: summary                                                                |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                 | Returns the unit constant corresponding to a specified unit category\'s    |
| method](../icons/privmethod.gif "Private method")                                       | GetCompBaseUnit                                                                                                                                 | computation base unit.                                                     |
|                                                                                         |                                                                                                                                                 | :::                                                                        |
+-----------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------+----------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IUnitsOfMeasure[]{#LST9E9CC4A2_4}](M_Intergraph_CoordSystems_UnitsOfMeasure_Intergraph_CoordSystems_IUnitsOfMeasure_GetUnitID.htm)             | ::: summary                                                                |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                 | Returns the unit identification number of a specified unit. This method    |
| method](../icons/privmethod.gif "Private method")                                       | GetUnitID                                                                                                                                       | requires as input the unit type (angle, distance, and so forth), the unit  |
|                                                                                         |                                                                                                                                                 | name (rad, m, and so forth), and a flag indicating whether the unit name   |
|                                                                                         |                                                                                                                                                 | comparison is case-sensitive.                                              |
|                                                                                         |                                                                                                                                                 | :::                                                                        |
+-----------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------+----------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IUnitsOfMeasure[]{#LST9E9CC4A2_5}](M_Intergraph_CoordSystems_UnitsOfMeasure_Intergraph_CoordSystems_IUnitsOfMeasure_GetUnitIDs.htm)            | ::: summary                                                                |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                 | Returns an array of all unit identification numbers that are applicable    |
| method](../icons/privmethod.gif "Private method")                                       | GetUnitIDs(UnitTypeConstants)                                                                                                                   | for a specified unit category.                                             |
|                                                                                         |                                                                                                                                                 | :::                                                                        |
+-----------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------+----------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IUnitsOfMeasure[]{#LST9E9CC4A2_6}](M_Intergraph_CoordSystems_UnitsOfMeasure_Intergraph_CoordSystems_IUnitsOfMeasure_GetUnitIDs_1.htm)          | ::: summary                                                                |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                 | Returns an array of unit identification numbers that are applicable for a  |
| method](../icons/privmethod.gif "Private method")                                       | GetUnitIDs(UnitTypeConstants, CSUnitConstants)                                                                                                  | specified unit category. This method from the overloaded set of            |
|                                                                                         |                                                                                                                                                 | **GetUnitIDs** methods uses a filter to restrict the UnitID values         |
|                                                                                         |                                                                                                                                                 | returned in the output array.                                              |
|                                                                                         |                                                                                                                                                 | :::                                                                        |
+-----------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------+----------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IUnitsOfMeasure[]{#LST9E9CC4A2_7}](M_Intergraph_CoordSystems_UnitsOfMeasure_Intergraph_CoordSystems_IUnitsOfMeasure_GetUnitName.htm)           | ::: summary                                                                |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                 | Returns the unit name for a specified unit identification number.          |
| method](../icons/privmethod.gif "Private method")                                       | GetUnitName                                                                                                                                     | :::                                                                        |
+-----------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------+----------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IUnitsOfMeasure[]{#LST9E9CC4A2_8}](M_Intergraph_CoordSystems_UnitsOfMeasure_Intergraph_CoordSystems_IUnitsOfMeasure_LoadUserDefinedUnits.htm)  | ::: summary                                                                |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                 | Reads the user-defined measurement units from the system\'s storage and    |
| method](../icons/privmethod.gif "Private method")                                       | LoadUserDefinedUnits                                                                                                                            | adds them to the applicable unit categories.                               |
|                                                                                         |                                                                                                                                                 | :::                                                                        |
+-----------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------+----------------------------------------------------------------------------+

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
[UnitsOfMeasure Class](T_Intergraph_CoordSystems_UnitsOfMeasure.htm)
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
