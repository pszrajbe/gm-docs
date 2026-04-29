::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  UnitsOfMeasure[]{#LSTA1A684AC_0}
  IUnitsOfMeasure[]{#LSTA1A684AC_1}
  AddUserDefinedUnit Method

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Defines a unit of measure that is not available in the set of predefined
units. This method adds the new unit to a specified unit category
(type).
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
int IUnitsOfMeasure.AddUserDefinedUnit(
    UnitTypeConstants unitType,
    string unitName,
    double numCompBaseUnits,
    double unitOffset,
    string appName,
    string appVersionStr
)
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Private Function AddUserDefinedUnit ( 
    unitType As UnitTypeConstants,
    unitName As String,
    numCompBaseUnits As Double,
    unitOffset As Double,
    appName As String,
    appVersionStr As String
) As Integer Implements IUnitsOfMeasure.AddUserDefinedUnit
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private:
virtual int AddUserDefinedUnit(
    UnitTypeConstants unitType, 
    String^ unitName, 
    double numCompBaseUnits, 
    double unitOffset, 
    String^ appName, 
    String^ appVersionStr
) sealed = IUnitsOfMeasure::AddUserDefinedUnit
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private abstract AddUserDefinedUnit : 
        unitType : UnitTypeConstants * 
        unitName : string * 
        numCompBaseUnits : float * 
        unitOffset : float * 
        appName : string * 
        appVersionStr : string -> int 
private override AddUserDefinedUnit : 
        unitType : UnitTypeConstants * 
        unitName : string * 
        numCompBaseUnits : float * 
        unitOffset : float * 
        appName : string * 
        appVersionStr : string -> int 
```
:::
:::::::::
:::::::::::::::

#### Parameters {#parameters .subHeading}

[unitType]{.parameter}
:   Type: [Intergraph.CoordSystems[]{#LSTA1A684AC_2}](T_Intergraph_CoordSystems_UnitTypeConstants.htm)
    UnitTypeConstants\
    The measurement category (type). Range includes all valid
    [UnitTypeConstants](T_Intergraph_CoordSystems_UnitTypeConstants.htm)
    values.

[unitName]{.parameter}
:   Type: [System[]{#LSTA1A684AC_3}](https://docs.microsoft.com/dotnet/api/system.string){target="_blank"}
    String\
    The name for the unit being added.

[numCompBaseUnits]{.parameter}
:   Type: [System[]{#LSTA1A684AC_4}](https://docs.microsoft.com/dotnet/api/system.double){target="_blank"}
    Double\
    A conversion factor between the unit being added and the base unit
    of the measurement category. The base unit is multiplied by the
    value supplied in this parameter. For example, if the measurement
    category is linear (base units are meters), a value of 1.5 defines
    the new unit as 1.5 times the length of a meter.
    Note: The
    [GetCompBaseUnit(UnitTypeConstants)](M_Intergraph_CoordSystems_IUnitsOfMeasure_GetCompBaseUnit.htm)
    method returns the base unit.

[unitOffset]{.parameter}
:   Type: [System[]{#LSTA1A684AC_5}](https://docs.microsoft.com/dotnet/api/system.double){target="_blank"}
    Double\
    Provides an offset to the conversion. For example, converting
    between Celsius and Fahrenheit requires an offset of 32. Most units
    do not require an offset. For those typical cases, set this
    parameter to zero.

[appName]{.parameter}
:   Type: [System[]{#LSTA1A684AC_6}](https://docs.microsoft.com/dotnet/api/system.string){target="_blank"}
    String\
    The application name string. This parameter helps locate the
    system\'s storage of user-defined measurement unit information.

[appVersionStr]{.parameter}
:   Type: [System[]{#LSTA1A684AC_7}](https://docs.microsoft.com/dotnet/api/system.string){target="_blank"}
    String\
    The application version string. This parameter helps locate the
    system\'s storage of user-defined measurement unit information.

#### Return Value {#return-value .subHeading}

Type: [Int32](https://docs.microsoft.com/dotnet/api/system.int32){target="_blank"}\
The newly generated unit identification number for the new user-defined
unit.

#### Implements {#implements .subHeading}

[IUnitsOfMeasure[]{#LSTA1A684AC_8}](M_Intergraph_CoordSystems_IUnitsOfMeasure_AddUserDefinedUnit.htm)

AddUserDefinedUnit(UnitTypeConstants, String, Double, Double, String,
String)\
::::::::::::::::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
Besides the specified unit category (type), the **AddUserDefinedUnit**
method requires a conversion factor. The conversion factor is the ratio
between the unit being defined and the unit category\'s base unit of
measure (such as meters). Furthermore, an offset can be specified. The
return value of this method is the unit ID of the new unit.

The last requirement for defining a new unit is the application name and
version number. These values help determine the location where the
information is stored, which allows the [LoadUserDefinedUnits(String,
String)](M_Intergraph_CoordSystems_IUnitsOfMeasure_LoadUserDefinedUnits.htm)
method to locate the new unit information during subsequent invocations
of the application.
:::

::: {#seeAlsoSection .collapsibleAreaRegion}
[![](../icons/SectionExpanded.png){#ID3RBToggle .collapseToggle}See
Also]{.collapsibleRegionTitle onclick="SectionExpandCollapse('ID3RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID3RB', event)"
tabindex="0"}
:::

:::::::: {#ID3RBSection .collapsibleSection}
#### Reference {#reference .subHeading}

::: seeAlsoStyle
[UnitsOfMeasure Class](T_Intergraph_CoordSystems_UnitsOfMeasure.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::

::: seeAlsoStyle
[IUnitsOfMeasure[]{#LSTA1A684AC_9}](M_Intergraph_CoordSystems_IUnitsOfMeasure_DeleteUserDefinedUnit.htm)

DeleteUserDefinedUnit(UnitTypeConstants, Int32, String, String)
:::

::: seeAlsoStyle
[IUnitsOfMeasure[]{#LSTA1A684AC_10}](M_Intergraph_CoordSystems_IUnitsOfMeasure_GetCompBaseUnit.htm)

GetCompBaseUnit(UnitTypeConstants)
:::

::: seeAlsoStyle
[IUnitsOfMeasure[]{#LSTA1A684AC_11}](M_Intergraph_CoordSystems_IUnitsOfMeasure_LoadUserDefinedUnits.htm)

LoadUserDefinedUnits(String, String)
:::
::::::::
::::::::::::::::::::::::::::
:::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
