::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  UnitsOfMeasure[]{#LST5CBE504F_0}
  IUnitsOfMeasure[]{#LST5CBE504F_1}
  GetUnitID Method

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Returns the unit identification number of a specified unit. This method
requires as input the unit type (angle, distance, and so forth), the
unit name (rad, m, and so forth), and a flag indicating whether the unit
name comparison is case-sensitive.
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
int IUnitsOfMeasure.GetUnitID(
    UnitTypeConstants unitType,
    string unitName,
    bool caseFlag
)
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Private Function GetUnitID ( 
    unitType As UnitTypeConstants,
    unitName As String,
    caseFlag As Boolean
) As Integer Implements IUnitsOfMeasure.GetUnitID
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private:
virtual int GetUnitID(
    UnitTypeConstants unitType, 
    String^ unitName, 
    bool caseFlag
) sealed = IUnitsOfMeasure::GetUnitID
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private abstract GetUnitID : 
        unitType : UnitTypeConstants * 
        unitName : string * 
        caseFlag : bool -> int 
private override GetUnitID : 
        unitType : UnitTypeConstants * 
        unitName : string * 
        caseFlag : bool -> int 
```
:::
:::::::::
:::::::::::::::

#### Parameters {#parameters .subHeading}

[unitType]{.parameter}
:   Type: [Intergraph.CoordSystems[]{#LST5CBE504F_2}](T_Intergraph_CoordSystems_UnitTypeConstants.htm)
    UnitTypeConstants\
    The measurement category (type). Range includes all valid
    [UnitTypeConstants](T_Intergraph_CoordSystems_UnitTypeConstants.htm)
    values.

[unitName]{.parameter}
:   Type: [System[]{#LST5CBE504F_3}](https://docs.microsoft.com/dotnet/api/system.string){target="_blank"}
    String\
    The name (ft, in, and so forth) of the measurement unit whose
    identification number is being returned.

[caseFlag]{.parameter}
:   Type: [System[]{#LST5CBE504F_4}](https://docs.microsoft.com/dotnet/api/system.boolean){target="_blank"}
    Boolean\
    Specifes if the method is to be case sensitive. If this parameter is
    [true]{.code}, then the **unitName** must match in case.

#### Return Value {#return-value .subHeading}

Type: [Int32](https://docs.microsoft.com/dotnet/api/system.int32){target="_blank"}\
Unit identification number.

#### Implements {#implements .subHeading}

[IUnitsOfMeasure[]{#LST5CBE504F_5}](M_Intergraph_CoordSystems_IUnitsOfMeasure_GetUnitID.htm)

GetUnitID(UnitTypeConstants, String, Boolean)\
::::::::::::::::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
The value returned from the **GetUnitID** method is a value that
corresponds to either a
[UnitConstants](T_Intergraph_CoordSystems_UnitConstants.htm) entry (in
the case of predefined units) or the return value from a previous call
to the [AddUserDefinedUnit(UnitTypeConstants, String, Double, Double,
String,
String)](M_Intergraph_CoordSystems_IUnitsOfMeasure_AddUserDefinedUnit.htm)
method.
:::

::: {#seeAlsoSection .collapsibleAreaRegion}
[![](../icons/SectionExpanded.png){#ID3RBToggle .collapseToggle}See
Also]{.collapsibleRegionTitle onclick="SectionExpandCollapse('ID3RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID3RB', event)"
tabindex="0"}
:::

:::::: {#ID3RBSection .collapsibleSection}
#### Reference {#reference .subHeading}

::: seeAlsoStyle
[UnitsOfMeasure Class](T_Intergraph_CoordSystems_UnitsOfMeasure.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::

::: seeAlsoStyle
[IUnitsOfMeasure[]{#LST5CBE504F_6}](M_Intergraph_CoordSystems_IUnitsOfMeasure_GetUnitName.htm)

GetUnitName(Int32)
:::
::::::
::::::::::::::::::::::::::
:::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
