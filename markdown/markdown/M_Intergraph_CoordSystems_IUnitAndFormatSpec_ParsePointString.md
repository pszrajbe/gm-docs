::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::::::::::::::::::::::: pageBody
::::::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  IUnitAndFormatSpec[]{#LSTFC0E9784_0}
  ParsePointString Method

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Parses the given point string to produce a point in computational base
units. This method assumes that the point string is expressed in the
correct unit type(s) for the given point type.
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
void ParsePointString(
    CSPointStringConstants pointStringType,
    string pointString,
    out double x,
    out double y,
    out double z
)
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Sub ParsePointString ( 
    pointStringType As CSPointStringConstants,
    pointString As String,
    <OutAttribute> ByRef x As Double,
    <OutAttribute> ByRef y As Double,
    <OutAttribute> ByRef z As Double
)
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
void ParsePointString(
    CSPointStringConstants pointStringType, 
    String^ pointString, 
    [OutAttribute] double% x, 
    [OutAttribute] double% y, 
    [OutAttribute] double% z
)
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
abstract ParsePointString : 
        pointStringType : CSPointStringConstants * 
        pointString : string * 
        x : float byref * 
        y : float byref * 
        z : float byref -> unit 
```
:::
:::::::::
:::::::::::::::

#### Parameters {#parameters .subHeading}

[pointStringType]{.parameter}
:   Type: [Intergraph.CoordSystems[]{#LSTFC0E9784_1}](T_Intergraph_CoordSystems_CSPointStringConstants.htm)
    CSPointStringConstants\
    Type of point string to parse. Range includes all valid
    [CSPointStringConstants](T_Intergraph_CoordSystems_CSPointStringConstants.htm)
    values.

[pointString]{.parameter}
:   Type: [System[]{#LSTFC0E9784_2}](https://docs.microsoft.com/dotnet/api/system.string){target="_blank"}
    String\
    Point string to parse. The point string should be expressed in the
    correct unit type(s) for the given point type. Unit strings should
    not be appended to or embedded in the point string.

[x]{.parameter}
:   Type: [System[]{#LSTFC0E9784_3}](https://docs.microsoft.com/dotnet/api/system.double){target="_blank"}
    Double[]{#LSTFC0E9784_4}
    \
    X coordinate of point expressed in the appropriate computation base
    unit for the given point type parsed.

[y]{.parameter}
:   Type: [System[]{#LSTFC0E9784_5}](https://docs.microsoft.com/dotnet/api/system.double){target="_blank"}
    Double[]{#LSTFC0E9784_6}
    \
    Y coordinate of point expressed in the appropriate computation base
    unit for the given point type parsed.

[z]{.parameter}
:   Type: [System[]{#LSTFC0E9784_7}](https://docs.microsoft.com/dotnet/api/system.double){target="_blank"}
    Double[]{#LSTFC0E9784_8}
    \
    Z coordinate of point expressed in the appropriate computation base
    unit for the given point type parsed.
::::::::::::::::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
Units should not be appended to or embedded in the input point string.

Possible point strings include strings representing geographic,
projection, geocentric, paper, and local space rectangular coordinates.
Parsing a given character string representing a point includes the
following:

- Accounting for coordinate ordering for geographic point strings.
- Accounting for geographic hemisphere option for geographic point
  strings.
- Accounting for projection quadrant option for projection point
  strings.
- Converting the character string to a set of double precision values.
- Performing unit conversions between input/output units and
  computational base units.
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
[IUnitAndFormatSpec[]{#LSTFC0E9784_9}](M_Intergraph_CoordSystems_IUnitAndFormatSpec_FormatPointString.htm)

FormatPointString(CSPointStringConstants, Double, Double, Double)
:::

::: seeAlsoStyle
[IUnitAndFormatSpec[]{#LSTFC0E9784_10}](M_Intergraph_CoordSystems_IUnitAndFormatSpec_FormatValueString.htm)

FormatValueString(CSValueStringConstants, Double)
:::

::: seeAlsoStyle
[IUnitAndFormatSpec[]{#LSTFC0E9784_11}](M_Intergraph_CoordSystems_IUnitAndFormatSpec_GetPointDescription.htm)

GetPointDescription(CSPointStringConstants, CSDescriptionConstants)
:::

::: seeAlsoStyle
[IUnitAndFormatSpec[]{#LSTFC0E9784_12}](M_Intergraph_CoordSystems_IUnitAndFormatSpec_ParseValueString.htm)

ParseValueString(CSValueStringConstants, String,
Double[]{#LSTFC0E9784_13}

)
:::
:::::::::
:::::::::::::::::::::::::::::
::::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
