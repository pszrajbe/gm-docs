::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::: pageBody
::::::::: {#TopicContent .topicContent}
+-----------------------------------------------------------------------+
| # IUnitsOfMeasure Methods                                             |
+-----------------------------------------------------------------------+

[]{.introStyle}

The [IUnitsOfMeasure](T_Intergraph_CoordSystems_IUnitsOfMeasure.htm)
type exposes the following members.

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID0RBToggle
.collapseToggle}Methods]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID0RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID0RB', event)"
tabindex="0"}
:::

::: {#ID0RBSection .collapsibleSection}
+-------------------------------------------------+----------------------------------------------------------------------------------------------+----------------------------------------------------------------------------+
|                                                 | Name                                                                                         | Description                                                                |
+=================================================+==============================================================================================+============================================================================+
| ![Public                                        | [AddUserDefinedUnit](M_Intergraph_CoordSystems_IUnitsOfMeasure_AddUserDefinedUnit.htm)       | ::: summary                                                                |
| method](../icons/pubmethod.gif "Public method") |                                                                                              | Defines a unit of measure that is not available in the set of predefined   |
|                                                 |                                                                                              | units. This method adds the new unit to a specified unit category (type).  |
|                                                 |                                                                                              | :::                                                                        |
+-------------------------------------------------+----------------------------------------------------------------------------------------------+----------------------------------------------------------------------------+
| ![Public                                        | [ConvertUnitToUnit](M_Intergraph_CoordSystems_IUnitsOfMeasure_ConvertUnitToUnit.htm)         | ::: summary                                                                |
| method](../icons/pubmethod.gif "Public method") |                                                                                              | Converts a value from one unit of measure to another unit of measure, such |
|                                                 |                                                                                              | as feet to meters. This method requires as input the unit category         |
|                                                 |                                                                                              | (distance, area, volume, and so forth), the value to convert, and the      |
|                                                 |                                                                                              | input and output unit identification numbers (UnitIDs).                    |
|                                                 |                                                                                              | :::                                                                        |
+-------------------------------------------------+----------------------------------------------------------------------------------------------+----------------------------------------------------------------------------+
| ![Public                                        | [DeleteUserDefinedUnit](M_Intergraph_CoordSystems_IUnitsOfMeasure_DeleteUserDefinedUnit.htm) | ::: summary                                                                |
| method](../icons/pubmethod.gif "Public method") |                                                                                              | Deletes a user-defined unit. A user-defined unit is a measurement unit     |
|                                                 |                                                                                              | created by the [AddUserDefinedUnit(UnitTypeConstants, String, Double,      |
|                                                 |                                                                                              | Double, String,                                                            |
|                                                 |                                                                                              | String)](M_Intergraph_CoordSystems_IUnitsOfMeasure_AddUserDefinedUnit.htm) |
|                                                 |                                                                                              | method.                                                                    |
|                                                 |                                                                                              | :::                                                                        |
+-------------------------------------------------+----------------------------------------------------------------------------------------------+----------------------------------------------------------------------------+
| ![Public                                        | [GetCompBaseUnit](M_Intergraph_CoordSystems_IUnitsOfMeasure_GetCompBaseUnit.htm)             | ::: summary                                                                |
| method](../icons/pubmethod.gif "Public method") |                                                                                              | Returns the unit constant corresponding to a specified unit category\'s    |
|                                                 |                                                                                              | computation base unit.                                                     |
|                                                 |                                                                                              | :::                                                                        |
+-------------------------------------------------+----------------------------------------------------------------------------------------------+----------------------------------------------------------------------------+
| ![Public                                        | [GetUnitID](M_Intergraph_CoordSystems_IUnitsOfMeasure_GetUnitID.htm)                         | ::: summary                                                                |
| method](../icons/pubmethod.gif "Public method") |                                                                                              | Returns the unit identification number of a specified unit. This method    |
|                                                 |                                                                                              | requires as input the unit type (angle, distance, and so forth), the unit  |
|                                                 |                                                                                              | name (rad, m, and so forth), and a flag indicating whether the unit name   |
|                                                 |                                                                                              | comparison is case-sensitive.                                              |
|                                                 |                                                                                              | :::                                                                        |
+-------------------------------------------------+----------------------------------------------------------------------------------------------+----------------------------------------------------------------------------+
| ![Public                                        | [GetUnitIDs(UnitTypeConstants)](M_Intergraph_CoordSystems_IUnitsOfMeasure_GetUnitIDs.htm)    | ::: summary                                                                |
| method](../icons/pubmethod.gif "Public method") |                                                                                              | Returns an array of all unit identification numbers that are applicable    |
|                                                 |                                                                                              | for a specified unit category.                                             |
|                                                 |                                                                                              | :::                                                                        |
+-------------------------------------------------+----------------------------------------------------------------------------------------------+----------------------------------------------------------------------------+
| ![Public                                        | [GetUnitIDs(UnitTypeConstants,                                                               | ::: summary                                                                |
| method](../icons/pubmethod.gif "Public method") | CSUnitConstants)](M_Intergraph_CoordSystems_IUnitsOfMeasure_GetUnitIDs_1.htm)                | Returns an array of unit identification numbers that are applicable for a  |
|                                                 |                                                                                              | specified unit category. This method from the overloaded set of            |
|                                                 |                                                                                              | **GetUnitIDs** methods uses a filter to restrict the UnitID values         |
|                                                 |                                                                                              | returned in the output array.                                              |
|                                                 |                                                                                              | :::                                                                        |
+-------------------------------------------------+----------------------------------------------------------------------------------------------+----------------------------------------------------------------------------+
| ![Public                                        | [GetUnitName](M_Intergraph_CoordSystems_IUnitsOfMeasure_GetUnitName.htm)                     | ::: summary                                                                |
| method](../icons/pubmethod.gif "Public method") |                                                                                              | Returns the unit name for a specified unit identification number.          |
|                                                 |                                                                                              | :::                                                                        |
+-------------------------------------------------+----------------------------------------------------------------------------------------------+----------------------------------------------------------------------------+
| ![Public                                        | [LoadUserDefinedUnits](M_Intergraph_CoordSystems_IUnitsOfMeasure_LoadUserDefinedUnits.htm)   | ::: summary                                                                |
| method](../icons/pubmethod.gif "Public method") |                                                                                              | Reads the user-defined measurement units from the system\'s storage and    |
|                                                 |                                                                                              | adds them to the applicable unit categories.                               |
|                                                 |                                                                                              | :::                                                                        |
+-------------------------------------------------+----------------------------------------------------------------------------------------------+----------------------------------------------------------------------------+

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
[IUnitsOfMeasure
Interface](T_Intergraph_CoordSystems_IUnitsOfMeasure.htm)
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
