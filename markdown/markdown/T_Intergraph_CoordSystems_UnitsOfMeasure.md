::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::::::::: {#TopicContent .topicContent}
+-----------------------------------------------------------------------+
| # UnitsOfMeasure Class                                                |
+-----------------------------------------------------------------------+

[]{.introStyle}

::: summary
The [UnitsOfMeasure]{.selflink} object implements the
[IUnitsOfMeasure](T_Intergraph_CoordSystems_IUnitsOfMeasure.htm)
interface to provide methods for conversions between units of measure,
for obtaining lists of units, and for management of user-defined
measurement units. The object also has an empty
[IDisposable](https://docs.microsoft.com/dotnet/api/system.idisposable){target="_blank"}
interface implementation. That formerly active implementation will be
removed in a future release.
:::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID0RBToggle
.collapseToggle}Inheritance Hierarchy]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID0RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID0RB', event)"
tabindex="0"}
:::

::: {#ID0RBSection .collapsibleSection}
[System[]{#LSTDC205BDC_0}](https://docs.microsoft.com/dotnet/api/system.object){target="_blank"}

Object\
  [Intergraph.CoordSystems[]{#LSTDC205BDC_1}]{.selflink}

UnitsOfMeasure\
:::

**Namespace:**
 [Intergraph.CoordSystems](N_Intergraph_CoordSystems.htm)\
**Assembly:**  Intergraph.CoordSystems (in Intergraph.CoordSystems.dll)
Version: 16.8

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Syntax]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

:::::::::::::::: {#ID2RBSection .collapsibleSection}
::::::::::::::: codeSnippetContainer
::::::: codeSnippetContainerTabs
::: {#ID1EDCA_tab1 .codeSnippetContainerTab}
[C#](#){onclick="javascript:ChangeTab('ID1EDCA','cs','1','4');return false;"}
:::

::: {#ID1EDCA_tab2 .codeSnippetContainerTab}
[VB](#){onclick="javascript:ChangeTab('ID1EDCA','vb','2','4');return false;"}
:::

::: {#ID1EDCA_tab3 .codeSnippetContainerTab}
[C++](#){onclick="javascript:ChangeTab('ID1EDCA','cpp','3','4');return false;"}
:::

::: {#ID1EDCA_tab4 .codeSnippetContainerTab}
[F#](#){onclick="javascript:ChangeTab('ID1EDCA','fs','4','4');return false;"}
:::
:::::::

::::::::: codeSnippetContainerCodeContainer
:::: codeSnippetToolBar
::: codeSnippetToolBarText
[Copy](# "Copy"){#ID1EDCA_copyCode .copyCodeSnippet
onclick="javascript:CopyToClipboard('ID1EDCA');return false;"}
:::
::::

::: {#ID1EDCA_code_Div1 .codeSnippetContainerCode style="display: block"}
``` {xml:space="preserve"}
public sealed class UnitsOfMeasure : IDisposable, 
    IUnitsOfMeasure
```
:::

::: {#ID1EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Public NotInheritable Class UnitsOfMeasure
    Implements IDisposable, IUnitsOfMeasure
```
:::

::: {#ID1EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
public ref class UnitsOfMeasure sealed : IDisposable, 
    IUnitsOfMeasure
```
:::

::: {#ID1EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
[<SealedAttribute>]
type UnitsOfMeasure =  
    class
        interface IDisposable
        interface IUnitsOfMeasure
    end
```
:::
:::::::::
:::::::::::::::
::::::::::::::::

The [UnitsOfMeasure]{.selflink} type exposes the following members.

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID3RBToggle
.collapseToggle}Constructors]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID3RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID3RB', event)"
tabindex="0"}
:::

::: {#ID3RBSection .collapsibleSection}
+-------------------------------------------------+----------------------------------------------------------------------------------------+-----------------------------+
|                                                 | Name                                                                                   | Description                 |
+=================================================+========================================================================================+=============================+
| ![Public                                        | [UnitsOfMeasure[]{#LSTDC205BDC_2}](M_Intergraph_CoordSystems_UnitsOfMeasure__ctor.htm) | ::: summary                 |
| method](../icons/pubmethod.gif "Public method") |                                                                                        | Creates a new units of      |
|                                                 |                                                                                        | measure object.             |
|                                                 |                                                                                        | :::                         |
+-------------------------------------------------+----------------------------------------------------------------------------------------+-----------------------------+
| ![Public                                        | [UnitsOfMeasure(UnitsOfMeasure)](M_Intergraph_CoordSystems_UnitsOfMeasure__ctor_1.htm) | ::: summary                 |
| method](../icons/pubmethod.gif "Public method") |                                                                                        | This constructor requiring  |
|                                                 |                                                                                        | an interop object is public |
|                                                 |                                                                                        | in order for Intergraph     |
|                                                 |                                                                                        | assemblies outside of the   |
|                                                 |                                                                                        | Coordinate Systems          |
|                                                 |                                                                                        | deliverable to be able to   |
|                                                 |                                                                                        | construct a                 |
|                                                 |                                                                                        | [UnitsOfMeasure]{.selflink} |
|                                                 |                                                                                        | object within their own API |
|                                                 |                                                                                        | that may be built           |
|                                                 |                                                                                        | referencing the Coordinate  |
|                                                 |                                                                                        | Systems interop assembly.   |
|                                                 |                                                                                        | Users who need to create a  |
|                                                 |                                                                                        | stand-alone                 |
|                                                 |                                                                                        | [UnitsOfMeasure]{.selflink} |
|                                                 |                                                                                        | object should use the       |
|                                                 |                                                                                        | public default constructor. |
|                                                 |                                                                                        | :::                         |
+-------------------------------------------------+----------------------------------------------------------------------------------------+-----------------------------+

[Top](#PageHeader)
:::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID4RBToggle
.collapseToggle}Properties]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID4RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID4RB', event)"
tabindex="0"}
:::

::: {#ID4RBSection .collapsibleSection}
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+-----------------------------+
|                                                       | Name                                                                                        | Description                 |
+=======================================================+=============================================================================================+=============================+
| ![Public                                              | [InteropUnitsOfMeasure](P_Intergraph_CoordSystems_UnitsOfMeasure_InteropUnitsOfMeasure.htm) | ::: summary                 |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | This property returns the   |
|                                                       |                                                                                             | internal interop            |
|                                                       |                                                                                             | UnitsOfMeasure used in this |
|                                                       |                                                                                             | implementation, in order    |
|                                                       |                                                                                             | for Intergraph assemblies   |
|                                                       |                                                                                             | outside of the Coordinate   |
|                                                       |                                                                                             | Systems deliverable to be   |
|                                                       |                                                                                             | able to pass a reference to |
|                                                       |                                                                                             | the interop UnitsOfMeasure  |
|                                                       |                                                                                             | object within their own API |
|                                                       |                                                                                             | that may be built           |
|                                                       |                                                                                             | referencing the Coordinate  |
|                                                       |                                                                                             | Systems interop assembly.   |
|                                                       |                                                                                             | These users will need this  |
|                                                       |                                                                                             | property in the case where  |
|                                                       |                                                                                             | they are given a public     |
|                                                       |                                                                                             | [UnitsOfMeasure]{.selflink} |
|                                                       |                                                                                             | object and need to use it   |
|                                                       |                                                                                             | in the context of API that  |
|                                                       |                                                                                             | requires the interop        |
|                                                       |                                                                                             | UnitsOfMeasure object.      |
|                                                       |                                                                                             | :::                         |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+-----------------------------+

[Top](#PageHeader)
:::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID5RBToggle
.collapseToggle}Explicit Interface Implementations]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID5RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID5RB', event)"
tabindex="0"}
:::

::: {#ID5RBSection .collapsibleSection}
+-----------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------+----------------------------------------------------------------------------+
|                                                                                         | Name                                                                                                                                            | Description                                                                |
+=========================================================================================+=================================================================================================================================================+============================================================================+
| ![Explicit interface                                                                    | [IUnitsOfMeasure[]{#LSTDC205BDC_3}](M_Intergraph_CoordSystems_UnitsOfMeasure_Intergraph_CoordSystems_IUnitsOfMeasure_AddUserDefinedUnit.htm)    | ::: summary                                                                |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                 | Defines a unit of measure that is not available in the set of predefined   |
| method](../icons/privmethod.gif "Private method")                                       | AddUserDefinedUnit                                                                                                                              | units. This method adds the new unit to a specified unit category (type).  |
|                                                                                         |                                                                                                                                                 | :::                                                                        |
+-----------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------+----------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IUnitsOfMeasure[]{#LSTDC205BDC_4}](M_Intergraph_CoordSystems_UnitsOfMeasure_Intergraph_CoordSystems_IUnitsOfMeasure_ConvertUnitToUnit.htm)     | ::: summary                                                                |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                 | Converts a value from one unit of measure to another unit of measure, such |
| method](../icons/privmethod.gif "Private method")                                       | ConvertUnitToUnit                                                                                                                               | as feet to meters. This method requires as input the unit category         |
|                                                                                         |                                                                                                                                                 | (distance, area, volume, and so forth), the value to convert, and the      |
|                                                                                         |                                                                                                                                                 | input and output unit identification numbers (UnitIDs).                    |
|                                                                                         |                                                                                                                                                 | :::                                                                        |
+-----------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------+----------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IUnitsOfMeasure[]{#LSTDC205BDC_5}](M_Intergraph_CoordSystems_UnitsOfMeasure_Intergraph_CoordSystems_IUnitsOfMeasure_DeleteUserDefinedUnit.htm) | ::: summary                                                                |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                 | Deletes a user-defined unit. A user-defined unit is a measurement unit     |
| method](../icons/privmethod.gif "Private method")                                       | DeleteUserDefinedUnit                                                                                                                           | created by the [AddUserDefinedUnit(UnitTypeConstants, String, Double,      |
|                                                                                         |                                                                                                                                                 | Double, String,                                                            |
|                                                                                         |                                                                                                                                                 | String)](M_Intergraph_CoordSystems_IUnitsOfMeasure_AddUserDefinedUnit.htm) |
|                                                                                         |                                                                                                                                                 | method.                                                                    |
|                                                                                         |                                                                                                                                                 | :::                                                                        |
+-----------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------+----------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IUnitsOfMeasure[]{#LSTDC205BDC_6}](M_Intergraph_CoordSystems_UnitsOfMeasure_Intergraph_CoordSystems_IUnitsOfMeasure_GetCompBaseUnit.htm)       | ::: summary                                                                |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                 | Returns the unit constant corresponding to a specified unit category\'s    |
| method](../icons/privmethod.gif "Private method")                                       | GetCompBaseUnit                                                                                                                                 | computation base unit.                                                     |
|                                                                                         |                                                                                                                                                 | :::                                                                        |
+-----------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------+----------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IUnitsOfMeasure[]{#LSTDC205BDC_7}](M_Intergraph_CoordSystems_UnitsOfMeasure_Intergraph_CoordSystems_IUnitsOfMeasure_GetUnitID.htm)             | ::: summary                                                                |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                 | Returns the unit identification number of a specified unit. This method    |
| method](../icons/privmethod.gif "Private method")                                       | GetUnitID                                                                                                                                       | requires as input the unit type (angle, distance, and so forth), the unit  |
|                                                                                         |                                                                                                                                                 | name (rad, m, and so forth), and a flag indicating whether the unit name   |
|                                                                                         |                                                                                                                                                 | comparison is case-sensitive.                                              |
|                                                                                         |                                                                                                                                                 | :::                                                                        |
+-----------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------+----------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IUnitsOfMeasure[]{#LSTDC205BDC_8}](M_Intergraph_CoordSystems_UnitsOfMeasure_Intergraph_CoordSystems_IUnitsOfMeasure_GetUnitIDs.htm)            | ::: summary                                                                |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                 | Returns an array of all unit identification numbers that are applicable    |
| method](../icons/privmethod.gif "Private method")                                       | GetUnitIDs(UnitTypeConstants)                                                                                                                   | for a specified unit category.                                             |
|                                                                                         |                                                                                                                                                 | :::                                                                        |
+-----------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------+----------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IUnitsOfMeasure[]{#LSTDC205BDC_9}](M_Intergraph_CoordSystems_UnitsOfMeasure_Intergraph_CoordSystems_IUnitsOfMeasure_GetUnitIDs_1.htm)          | ::: summary                                                                |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                 | Returns an array of unit identification numbers that are applicable for a  |
| method](../icons/privmethod.gif "Private method")                                       | GetUnitIDs(UnitTypeConstants, CSUnitConstants)                                                                                                  | specified unit category. This method from the overloaded set of            |
|                                                                                         |                                                                                                                                                 | **GetUnitIDs** methods uses a filter to restrict the UnitID values         |
|                                                                                         |                                                                                                                                                 | returned in the output array.                                              |
|                                                                                         |                                                                                                                                                 | :::                                                                        |
+-----------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------+----------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IUnitsOfMeasure[]{#LSTDC205BDC_10}](M_Intergraph_CoordSystems_UnitsOfMeasure_Intergraph_CoordSystems_IUnitsOfMeasure_GetUnitName.htm)          | ::: summary                                                                |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                 | Returns the unit name for a specified unit identification number.          |
| method](../icons/privmethod.gif "Private method")                                       | GetUnitName                                                                                                                                     | :::                                                                        |
+-----------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------+----------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IUnitsOfMeasure[]{#LSTDC205BDC_11}](M_Intergraph_CoordSystems_UnitsOfMeasure_Intergraph_CoordSystems_IUnitsOfMeasure_LoadUserDefinedUnits.htm) | ::: summary                                                                |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                 | Reads the user-defined measurement units from the system\'s storage and    |
| method](../icons/privmethod.gif "Private method")                                       | LoadUserDefinedUnits                                                                                                                            | adds them to the applicable unit categories.                               |
|                                                                                         |                                                                                                                                                 | :::                                                                        |
+-----------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------+----------------------------------------------------------------------------+

[Top](#PageHeader)
:::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID6RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID6RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID6RB', event)"
tabindex="0"}
:::

::: {#ID6RBSection .collapsibleSection}
The [IUnitsOfMeasure](T_Intergraph_CoordSystems_IUnitsOfMeasure.htm)
interface allows its implementations to contain predefined measurement
units, such as meter and square miles. Measurement units are grouped by
unit categories or types (distance, volume, mass, and so forth), which
are predefined. Each unit category has a base unit (such as meters for
distance). All other units in the category are defined by their
relationships to this base unit.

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
added to the system. The
[IUnitsOfMeasure](T_Intergraph_CoordSystems_IUnitsOfMeasure.htm)
interface contains methods for creating measurement units (but not unit
categories). The purpose of these user-defined units is to create units
of measure that are not included in the predefined units. User-defined
units must be created for existing unit categories. They also must have
a linear relationship (conversion factor) with the unit category\'s base
unit. For example, if a distance unit is needed for half meters, a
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
[![](../icons/SectionExpanded.png){#ID7RBToggle .collapseToggle}See
Also]{.collapsibleRegionTitle onclick="SectionExpandCollapse('ID7RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID7RB', event)"
tabindex="0"}
:::

:::: {#ID7RBSection .collapsibleSection}
#### Reference {#reference .subHeading}

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::
::::
::::::::::::::::::::::::::::::::
:::::::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
