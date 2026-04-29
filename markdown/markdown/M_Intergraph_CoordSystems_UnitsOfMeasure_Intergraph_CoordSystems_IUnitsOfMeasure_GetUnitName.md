::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  UnitsOfMeasure[]{#LST2C2D877_0}
  IUnitsOfMeasure[]{#LST2C2D877_1}
  GetUnitName Method

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Returns the unit name for a specified unit identification number.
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
string IUnitsOfMeasure.GetUnitName(
    int unitID
)
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Private Function GetUnitName ( 
    unitID As Integer
) As String Implements IUnitsOfMeasure.GetUnitName
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private:
virtual String^ GetUnitName(
    int unitID
) sealed = IUnitsOfMeasure::GetUnitName
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private abstract GetUnitName : 
        unitID : int -> string 
private override GetUnitName : 
        unitID : int -> string 
```
:::
:::::::::
:::::::::::::::

#### Parameters {#parameters .subHeading}

[unitID]{.parameter}
:   Type: [System[]{#LST2C2D877_2}](https://docs.microsoft.com/dotnet/api/system.int32){target="_blank"}
    Int32\
    The unit identification number for the unit whose name is to be
    returned. This value may be either a member of the
    [UnitConstants](T_Intergraph_CoordSystems_UnitConstants.htm)
    predefined list (cast as an integer) or the value returned from a
    previous call to the [AddUserDefinedUnit(UnitTypeConstants, String,
    Double, Double, String,
    String)](M_Intergraph_CoordSystems_IUnitsOfMeasure_AddUserDefinedUnit.htm)
    method.

#### Return Value {#return-value .subHeading}

Type: [String](https://docs.microsoft.com/dotnet/api/system.string){target="_blank"}\
The name of the measurement unit specified by the given unit
identification number.

#### Implements {#implements .subHeading}

[IUnitsOfMeasure[]{#LST2C2D877_3}](M_Intergraph_CoordSystems_IUnitsOfMeasure_GetUnitName.htm)

GetUnitName(Int32)\
::::::::::::::::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
A typical use of the **GetUnitName** method is within a loop to create a
list of measurement unit names for a selected unit category.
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
[IUnitsOfMeasure[]{#LST2C2D877_4}](M_Intergraph_CoordSystems_IUnitsOfMeasure_GetUnitID.htm)

GetUnitID(UnitTypeConstants, String, Boolean)
:::
::::::
::::::::::::::::::::::::::
:::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
