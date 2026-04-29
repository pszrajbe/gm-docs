::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  IUnitsOfMeasure[]{#LSTC2E41AA9_0}
  DeleteUserDefinedUnit Method

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Deletes a user-defined unit. A user-defined unit is a measurement unit
created by the [AddUserDefinedUnit(UnitTypeConstants, String, Double,
Double, String,
String)](M_Intergraph_CoordSystems_IUnitsOfMeasure_AddUserDefinedUnit.htm)
method.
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
void DeleteUserDefinedUnit(
    UnitTypeConstants unitType,
    int unitID,
    string appName,
    string appVersionStr
)
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Sub DeleteUserDefinedUnit ( 
    unitType As UnitTypeConstants,
    unitID As Integer,
    appName As String,
    appVersionStr As String
)
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
void DeleteUserDefinedUnit(
    UnitTypeConstants unitType, 
    int unitID, 
    String^ appName, 
    String^ appVersionStr
)
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
abstract DeleteUserDefinedUnit : 
        unitType : UnitTypeConstants * 
        unitID : int * 
        appName : string * 
        appVersionStr : string -> unit 
```
:::
:::::::::
:::::::::::::::

#### Parameters {#parameters .subHeading}

[unitType]{.parameter}
:   Type: [Intergraph.CoordSystems[]{#LSTC2E41AA9_1}](T_Intergraph_CoordSystems_UnitTypeConstants.htm)
    UnitTypeConstants\
    The measurement category (type). Range includes all valid
    [UnitTypeConstants](T_Intergraph_CoordSystems_UnitTypeConstants.htm)
    values.

[unitID]{.parameter}
:   Type: [System[]{#LSTC2E41AA9_2}](https://docs.microsoft.com/dotnet/api/system.int32){target="_blank"}
    Int32\
    The unit identification number of the user-defined unit to delete.

[appName]{.parameter}
:   Type: [System[]{#LSTC2E41AA9_3}](https://docs.microsoft.com/dotnet/api/system.string){target="_blank"}
    String\
    The application name string. This parameter helps locate the
    system\'s storage of user-defined measurement unit information.

[appVersionStr]{.parameter}
:   Type: [System[]{#LSTC2E41AA9_4}](https://docs.microsoft.com/dotnet/api/system.string){target="_blank"}
    String\
    The application version string. This parameter helps locate the
    system\'s storage of user-defined measurement unit information.
::::::::::::::::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
The **DeleteUserDefinedUnit** method requires the unit category (type),
unit identification number, and the application name and version
information as input parameters. The unit category and unit
identification number specify the measurement unit to delete. The
application name and version allow the method to locate the information
to delete.

Only units previously created with the
[AddUserDefinedUnit(UnitTypeConstants, String, Double, Double, String,
String)](M_Intergraph_CoordSystems_IUnitsOfMeasure_AddUserDefinedUnit.htm)
method can be deleted. An attempt to delete using a UnitID of a
predefined unit produces an error.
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
[IUnitsOfMeasure
Interface](T_Intergraph_CoordSystems_IUnitsOfMeasure.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::

::: seeAlsoStyle
[IUnitsOfMeasure[]{#LSTC2E41AA9_5}](M_Intergraph_CoordSystems_IUnitsOfMeasure_AddUserDefinedUnit.htm)

AddUserDefinedUnit(UnitTypeConstants, String, Double, Double, String,
String)
:::
::::::
::::::::::::::::::::::::::
:::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
