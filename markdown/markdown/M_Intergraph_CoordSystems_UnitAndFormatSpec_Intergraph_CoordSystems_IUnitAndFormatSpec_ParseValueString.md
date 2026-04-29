::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::::::::::::::::::::::: pageBody
::::::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  UnitAndFormatSpec[]{#LSTAD888B70_0}
  IUnitAndFormatSpec[]{#LSTAD888B70_1}
  ParseValueString Method

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Parses the given value string to produce a computational base value.
This method assumes that the value string is expressed in the correct
unit type for the type returned.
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
void IUnitAndFormatSpec.ParseValueString(
    CSValueStringConstants valueStringType,
    string valueString,
    out double value
)
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Private Sub ParseValueString ( 
    valueStringType As CSValueStringConstants,
    valueString As String,
    <OutAttribute> ByRef value As Double
) Implements IUnitAndFormatSpec.ParseValueString
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private:
virtual void ParseValueString(
    CSValueStringConstants valueStringType, 
    String^ valueString, 
    [OutAttribute] double% value
) sealed = IUnitAndFormatSpec::ParseValueString
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private abstract ParseValueString : 
        valueStringType : CSValueStringConstants * 
        valueString : string * 
        value : float byref -> unit 
private override ParseValueString : 
        valueStringType : CSValueStringConstants * 
        valueString : string * 
        value : float byref -> unit 
```
:::
:::::::::
:::::::::::::::

#### Parameters {#parameters .subHeading}

[valueStringType]{.parameter}
:   Type: [Intergraph.CoordSystems[]{#LSTAD888B70_2}](T_Intergraph_CoordSystems_CSValueStringConstants.htm)
    CSValueStringConstants\
    Type of value string to parse. Range includes all valid
    [CSValueStringConstants](T_Intergraph_CoordSystems_CSValueStringConstants.htm)
    values.

[valueString]{.parameter}
:   Type: [System[]{#LSTAD888B70_3}](https://docs.microsoft.com/dotnet/api/system.string){target="_blank"}
    String\
    Value string to parse. The value string should be expressed in the
    correct unit type for the type of return value. A unit string should
    not be appended to the value string.

[value]{.parameter}
:   Type: [System[]{#LSTAD888B70_4}](https://docs.microsoft.com/dotnet/api/system.double){target="_blank"}
    Double[]{#LSTAD888B70_5}
    \
    Value expressed in the appropriate computation base unit for the
    given value type parsed.

#### Implements {#implements .subHeading}

[IUnitAndFormatSpec[]{#LSTAD888B70_6}](M_Intergraph_CoordSystems_IUnitAndFormatSpec_ParseValueString.htm)

ParseValueString(CSValueStringConstants, String,
Double[]{#LSTAD888B70_7}

)\
::::::::::::::::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
Do not append units to the input value string.

Possible value strings include the following:

- Angle
- Area
- Azimuth
- Bearing
- Distance
- Geocentric X, Y, and Z
- Height
- Latitude
- Longitude
- Paper area
- Paper distance
- Paper height
- Paper X and Y
- Paper volume
- Projection X and Y
- Volume
- Time
- Z height (local space rectangular system)

Parsing a given character string representing a value includes the
following:

- Accounting for projection quadrant option for projection X and Y
  values.
- Accounting for geographic hemisphere option for longitude and latitude
  values.
- Accounting for azimuth start and direction for azimuth values.
- Accounting for special formatting for bearing values.
- Converting the character string to a double precision value.
- Performing a unit conversion between input/output unit and
  computational base unit.
:::

::: {#seeAlsoSection .collapsibleAreaRegion}
[![](../icons/SectionExpanded.png){#ID3RBToggle .collapseToggle}See
Also]{.collapsibleRegionTitle onclick="SectionExpandCollapse('ID3RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID3RB', event)"
tabindex="0"}
:::

::::::::: {#ID3RBSection .collapsibleSection}
#### Reference {#reference .subHeading}

::: seeAlsoStyle
[UnitAndFormatSpec
Class](T_Intergraph_CoordSystems_UnitAndFormatSpec.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::

::: seeAlsoStyle
[IUnitAndFormatSpec[]{#LSTAD888B70_8}](M_Intergraph_CoordSystems_IUnitAndFormatSpec_FormatPointString.htm)

FormatPointString(CSPointStringConstants, Double, Double, Double)
:::

::: seeAlsoStyle
[IUnitAndFormatSpec[]{#LSTAD888B70_9}](M_Intergraph_CoordSystems_IUnitAndFormatSpec_FormatValueString.htm)

FormatValueString(CSValueStringConstants, Double)
:::

::: seeAlsoStyle
[IUnitAndFormatSpec[]{#LSTAD888B70_10}](M_Intergraph_CoordSystems_IUnitAndFormatSpec_GetPointDescription.htm)

GetPointDescription(CSPointStringConstants, CSDescriptionConstants)
:::

::: seeAlsoStyle
[IUnitAndFormatSpec[]{#LSTAD888B70_11}](M_Intergraph_CoordSystems_IUnitAndFormatSpec_ParsePointString.htm)

ParsePointString(CSPointStringConstants, String,
Double[]{#LSTAD888B70_12}

, Double[]{#LSTAD888B70_13}

, Double[]{#LSTAD888B70_14}

)
:::
:::::::::
:::::::::::::::::::::::::::::
::::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
