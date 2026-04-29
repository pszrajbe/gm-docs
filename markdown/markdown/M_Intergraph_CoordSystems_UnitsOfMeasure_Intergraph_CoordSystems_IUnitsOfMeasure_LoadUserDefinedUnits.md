::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::::::::::::::::::::: pageBody
::::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  UnitsOfMeasure[]{#LST1CC4FB91_0}
  IUnitsOfMeasure[]{#LST1CC4FB91_1}
  LoadUserDefinedUnits Method

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Reads the user-defined measurement units from the system\'s storage and
adds them to the applicable unit categories.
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
void IUnitsOfMeasure.LoadUserDefinedUnits(
    string appName,
    string appVersionStr
)
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Private Sub LoadUserDefinedUnits ( 
    appName As String,
    appVersionStr As String
) Implements IUnitsOfMeasure.LoadUserDefinedUnits
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private:
virtual void LoadUserDefinedUnits(
    String^ appName, 
    String^ appVersionStr
) sealed = IUnitsOfMeasure::LoadUserDefinedUnits
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private abstract LoadUserDefinedUnits : 
        appName : string * 
        appVersionStr : string -> unit 
private override LoadUserDefinedUnits : 
        appName : string * 
        appVersionStr : string -> unit 
```
:::
:::::::::
:::::::::::::::

#### Parameters {#parameters .subHeading}

[appName]{.parameter}
:   Type: [System[]{#LST1CC4FB91_2}](https://docs.microsoft.com/dotnet/api/system.string){target="_blank"}
    String\
    The application name string. This parameter helps locate the
    system\'s storage of user-defined measurement unit information.

[appVersionStr]{.parameter}
:   Type: [System[]{#LST1CC4FB91_3}](https://docs.microsoft.com/dotnet/api/system.string){target="_blank"}
    String\
    The application version string. This parameter helps locate the
    system\'s storage of user-defined measurement unit information.

#### Implements {#implements .subHeading}

[IUnitsOfMeasure[]{#LST1CC4FB91_4}](M_Intergraph_CoordSystems_IUnitsOfMeasure_LoadUserDefinedUnits.htm)

LoadUserDefinedUnits(String, String)\
::::::::::::::::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
Typically the **LoadUserDefinedUnits** method is called once during
application startup, so that any user-defined units previously added to
the application are available during the current session.
:::

::: {#seeAlsoSection .collapsibleAreaRegion}
[![](../icons/SectionExpanded.png){#ID3RBToggle .collapseToggle}See
Also]{.collapsibleRegionTitle onclick="SectionExpandCollapse('ID3RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID3RB', event)"
tabindex="0"}
:::

::::::: {#ID3RBSection .collapsibleSection}
#### Reference {#reference .subHeading}

::: seeAlsoStyle
[UnitsOfMeasure Class](T_Intergraph_CoordSystems_UnitsOfMeasure.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::

::: seeAlsoStyle
[IUnitsOfMeasure[]{#LST1CC4FB91_5}](M_Intergraph_CoordSystems_IUnitsOfMeasure_AddUserDefinedUnit.htm)

AddUserDefinedUnit(UnitTypeConstants, String, Double, Double, String,
String)
:::

::: seeAlsoStyle
[IUnitsOfMeasure[]{#LST1CC4FB91_6}](M_Intergraph_CoordSystems_IUnitsOfMeasure_DeleteUserDefinedUnit.htm)

DeleteUserDefinedUnit(UnitTypeConstants, Int32, String, String)
:::
:::::::
:::::::::::::::::::::::::::
::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
