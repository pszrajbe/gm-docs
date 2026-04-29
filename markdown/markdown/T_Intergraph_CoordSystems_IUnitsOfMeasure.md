::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::: {#TopicContent .topicContent}
+-----------------------------------------------------------------------+
| # IUnitsOfMeasure Interface                                           |
+-----------------------------------------------------------------------+

[]{.introStyle}

::: summary
The [IUnitsOfMeasure]{.selflink} interface defines methods for
conversions between units of measure, for obtaining lists of units, and
for management of user-defined measurement units.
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
public interface IUnitsOfMeasure
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Public Interface IUnitsOfMeasure
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
public interface class IUnitsOfMeasure
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
type IUnitsOfMeasure =  interface end
```
:::
:::::::::
:::::::::::::::
::::::::::::::::

The [IUnitsOfMeasure]{.selflink} type exposes the following members.

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Methods]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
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

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID3RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID3RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID3RB', event)"
tabindex="0"}
:::

::: {#ID3RBSection .collapsibleSection}
The [IUnitsOfMeasure]{.selflink} interface allows its implementations to
contain predefined measurement units, such as meter and square miles.
Measurement units are grouped by unit categories or types (distance,
volume, mass, and so forth), which are predefined. Each unit category
has a base unit (such as meters for distance). All other units in the
category are defined by their relationships to this base unit.

Unit categories and measurement units have a name and an identification
number. The name describes the unit category or measurement unit.
Predefined unit and unit category names may be translated when the
Coordinate Systems deliverable is localized for a particular region. The
identification number is an integer value that may correspond to a
predefined constant. Constants exist for unit categories and for
measurement units. For example, \"angle\" is a category name. Its
corresponding identification number uses the constant value
[igUnitAngle]{.code}. \"rad\" is a measurement unit name. Its
corresponding identification number uses the constant value
[igAngleRadian]{.code}.

For measurement units it is also possible for the identification number
to correspond to a value generated when a user-defined unit has been
added to the system. The [IUnitsOfMeasure]{.selflink} interface contains
methods for creating measurement units (but not unit categories). The
purpose of these user-defined units is to create units of measure that
are not included in the predefined units. User-defined units must be
created for existing unit categories. They also must have a linear
relationship (conversion factor) with the unit category\'s base unit.
For example, if a distance unit is needed for half meters, a
user-defined unit could be created. Within the distance type (category),
the half meter unit would have a conversion factor of 0.5, which is the
number of base units (meters) in a half meter.

User-defined units also allow offsets. For example, with the temperature
type, the relationship between Celsius and the base Kelvin unit is
defined by an offset of 273.15.

User-defined measurement units are saved in the system and may be loaded
during subsequent invocations of an application. Loading brings into the
run-time system the unit identification numbers that are used to return
the unit name, perform conversion, and allow deletions (user-defined
units only).

The identification numbers for user-defined units are unique integer
values that are generated when the units are first created. These
numbers are in a different range from the predefined constants for the
predefined units.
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
