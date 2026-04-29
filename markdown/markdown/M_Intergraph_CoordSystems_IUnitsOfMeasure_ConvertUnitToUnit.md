::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  IUnitsOfMeasure[]{#LST987065EC_0}
  ConvertUnitToUnit Method

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Converts a value from one unit of measure to another unit of measure,
such as feet to meters. This method requires as input the unit category
(distance, area, volume, and so forth), the value to convert, and the
input and output unit identification numbers (UnitIDs).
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
double ConvertUnitToUnit(
    UnitTypeConstants unitType,
    double valueIn,
    int unitIDFrom,
    int unitIDTo
)
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Function ConvertUnitToUnit ( 
    unitType As UnitTypeConstants,
    valueIn As Double,
    unitIDFrom As Integer,
    unitIDTo As Integer
) As Double
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
double ConvertUnitToUnit(
    UnitTypeConstants unitType, 
    double valueIn, 
    int unitIDFrom, 
    int unitIDTo
)
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
abstract ConvertUnitToUnit : 
        unitType : UnitTypeConstants * 
        valueIn : float * 
        unitIDFrom : int * 
        unitIDTo : int -> float 
```
:::
:::::::::
:::::::::::::::

#### Parameters {#parameters .subHeading}

[unitType]{.parameter}
:   Type: [Intergraph.CoordSystems[]{#LST987065EC_1}](T_Intergraph_CoordSystems_UnitTypeConstants.htm)
    UnitTypeConstants\
    The measurement category (type). Range includes all valid
    [UnitTypeConstants](T_Intergraph_CoordSystems_UnitTypeConstants.htm)
    values.

[valueIn]{.parameter}
:   Type: [System[]{#LST987065EC_2}](https://docs.microsoft.com/dotnet/api/system.double){target="_blank"}
    Double\
    The value to convert.

[unitIDFrom]{.parameter}
:   Type: [System[]{#LST987065EC_3}](https://docs.microsoft.com/dotnet/api/system.int32){target="_blank"}
    Int32\
    The unit identification number corresponding to the unit (meters,
    feet, radians, and so forth) of the input value. This value must be
    for a unit that is applicable for the unit category specified by the
    **unitType** parameter. This value may be either a member of the
    [UnitConstants](T_Intergraph_CoordSystems_UnitConstants.htm)
    predefined list or the integer value returned from a previous call
    to the [AddUserDefinedUnit(UnitTypeConstants, String, Double,
    Double, String,
    String)](M_Intergraph_CoordSystems_IUnitsOfMeasure_AddUserDefinedUnit.htm)
    method.

[unitIDTo]{.parameter}
:   Type: [System[]{#LST987065EC_4}](https://docs.microsoft.com/dotnet/api/system.int32){target="_blank"}
    Int32\
    The unit identification number corresponding to the unit (meters,
    feet, radians, and so forth) of the output (converted) value. This
    value must be for a unit that is applicable for the unit category
    specified by the **unitType** parameter. This value may be either a
    member of the
    [UnitConstants](T_Intergraph_CoordSystems_UnitConstants.htm)
    predefined list or the integer value returned from a previous call
    to the [AddUserDefinedUnit(UnitTypeConstants, String, Double,
    Double, String,
    String)](M_Intergraph_CoordSystems_IUnitsOfMeasure_AddUserDefinedUnit.htm)
    method.

#### Return Value {#return-value .subHeading}

Type: [Double](https://docs.microsoft.com/dotnet/api/system.double){target="_blank"}\
The converted value.
::::::::::::::::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
Input and output units are specified by integer UnitIDs. Acceptable
values depend on the specified unit category. The From and To units must
both belong to the specified unit category. For example, feet
([igDistanceFoot]{.code}) and meters ([igDistanceMeter]{.code}) are both
acceptable units for the distance unit category
([igUnitDistance]{.code}), but not for the angle unit category
([igUnitAngle]{.code}).

The
[GetUnitIDs(UnitTypeConstants)](M_Intergraph_CoordSystems_IUnitsOfMeasure_GetUnitIDs.htm)
and [GetUnitIDs(UnitTypeConstants,
CSUnitConstants)](M_Intergraph_CoordSystems_IUnitsOfMeasure_GetUnitIDs_1.htm)
methods return a list of acceptable units for a specified unit category.
UnitID values may be translated to unit name strings using the
[GetUnitName(Int32)](M_Intergraph_CoordSystems_IUnitsOfMeasure_GetUnitName.htm)
method.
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
[IUnitsOfMeasure
Interface](T_Intergraph_CoordSystems_IUnitsOfMeasure.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::

::: seeAlsoStyle
[IUnitsOfMeasure[]{#LST987065EC_5}](M_Intergraph_CoordSystems_IUnitsOfMeasure_GetUnitID.htm)

GetUnitID(UnitTypeConstants, String, Boolean)
:::

::: seeAlsoStyle
[IUnitsOfMeasure[]{#LST987065EC_6}](M_Intergraph_CoordSystems_IUnitsOfMeasure_GetUnitIDs.htm)

GetUnitIDs(UnitTypeConstants)
:::

::: seeAlsoStyle
[IUnitsOfMeasure[]{#LST987065EC_7}](M_Intergraph_CoordSystems_IUnitsOfMeasure_GetUnitIDs_1.htm)

GetUnitIDs(UnitTypeConstants, CSUnitConstants)
:::
::::::::
::::::::::::::::::::::::::::
:::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
