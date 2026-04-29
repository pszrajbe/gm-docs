::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::::::::::::::::::::::: pageBody
::::::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  IUnitAndFormatSpec[]{#LST2DE34DBC_0}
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
void ParseValueString(
    CSValueStringConstants valueStringType,
    string valueString,
    out double value
)
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Sub ParseValueString ( 
    valueStringType As CSValueStringConstants,
    valueString As String,
    <OutAttribute> ByRef value As Double
)
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
void ParseValueString(
    CSValueStringConstants valueStringType, 
    String^ valueString, 
    [OutAttribute] double% value
)
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
abstract ParseValueString : 
        valueStringType : CSValueStringConstants * 
        valueString : string * 
        value : float byref -> unit 
```
:::
:::::::::
:::::::::::::::

#### Parameters {#parameters .subHeading}

[valueStringType]{.parameter}
:   Type: [Intergraph.CoordSystems[]{#LST2DE34DBC_1}](T_Intergraph_CoordSystems_CSValueStringConstants.htm)
    CSValueStringConstants\
    Type of value string to parse. Range includes all valid
    [CSValueStringConstants](T_Intergraph_CoordSystems_CSValueStringConstants.htm)
    values.

[valueString]{.parameter}
:   Type: [System[]{#LST2DE34DBC_2}](https://docs.microsoft.com/dotnet/api/system.string){target="_blank"}
    String\
    Value string to parse. The value string should be expressed in the
    correct unit type for the type of return value. A unit string should
    not be appended to the value string.

[value]{.parameter}
:   Type: [System[]{#LST2DE34DBC_3}](https://docs.microsoft.com/dotnet/api/system.double){target="_blank"}
    Double[]{#LST2DE34DBC_4}
    \
    Value expressed in the appropriate computation base unit for the
    given value type parsed.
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
[IUnitAndFormatSpec
Interface](T_Intergraph_CoordSystems_IUnitAndFormatSpec.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::

::: seeAlsoStyle
[IUnitAndFormatSpec[]{#LST2DE34DBC_5}](M_Intergraph_CoordSystems_IUnitAndFormatSpec_FormatPointString.htm)

FormatPointString(CSPointStringConstants, Double, Double, Double)
:::

::: seeAlsoStyle
[IUnitAndFormatSpec[]{#LST2DE34DBC_6}](M_Intergraph_CoordSystems_IUnitAndFormatSpec_FormatValueString.htm)

FormatValueString(CSValueStringConstants, Double)
:::

::: seeAlsoStyle
[IUnitAndFormatSpec[]{#LST2DE34DBC_7}](M_Intergraph_CoordSystems_IUnitAndFormatSpec_GetPointDescription.htm)

GetPointDescription(CSPointStringConstants, CSDescriptionConstants)
:::

::: seeAlsoStyle
[IUnitAndFormatSpec[]{#LST2DE34DBC_8}](M_Intergraph_CoordSystems_IUnitAndFormatSpec_ParsePointString.htm)

ParsePointString(CSPointStringConstants, String,
Double[]{#LST2DE34DBC_9}

, Double[]{#LST2DE34DBC_10}

, Double[]{#LST2DE34DBC_11}

)
:::
:::::::::
:::::::::::::::::::::::::::::
::::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
