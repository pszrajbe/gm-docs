::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::::::::::::::::::::::: pageBody
::::::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  IUnitAndFormatSpec[]{#LST7E8D4D91_0}
  FormatValueString Method

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Formats the given value to produce a value string. This value string is
expressed in the correct unit type for the given value type.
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
string FormatValueString(
    CSValueStringConstants valueStringType,
    double value
)
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Function FormatValueString ( 
    valueStringType As CSValueStringConstants,
    value As Double
) As String
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
String^ FormatValueString(
    CSValueStringConstants valueStringType, 
    double value
)
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
abstract FormatValueString : 
        valueStringType : CSValueStringConstants * 
        value : float -> string 
```
:::
:::::::::
:::::::::::::::

#### Parameters {#parameters .subHeading}

[valueStringType]{.parameter}
:   Type: [Intergraph.CoordSystems[]{#LST7E8D4D91_1}](T_Intergraph_CoordSystems_CSValueStringConstants.htm)
    CSValueStringConstants\
    Type of value string to format. Range includes all valid
    [CSValueStringConstants](T_Intergraph_CoordSystems_CSValueStringConstants.htm)
    values.

[value]{.parameter}
:   Type: [System[]{#LST7E8D4D91_2}](https://docs.microsoft.com/dotnet/api/system.double){target="_blank"}
    Double\
    Value expressed in the appropriate computation base unit for the
    given value type to format.

#### Return Value {#return-value .subHeading}

Type: [String](https://docs.microsoft.com/dotnet/api/system.string){target="_blank"}\
Value string formatted and expressed in the correct I/O unit for the
type of value.
::::::::::::::::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
A unit string is not appended to the produced value string.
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
[IUnitAndFormatSpec[]{#LST7E8D4D91_3}](M_Intergraph_CoordSystems_IUnitAndFormatSpec_FormatPointString.htm)

FormatPointString(CSPointStringConstants, Double, Double, Double)
:::

::: seeAlsoStyle
[IUnitAndFormatSpec[]{#LST7E8D4D91_4}](M_Intergraph_CoordSystems_IUnitAndFormatSpec_GetPointDescription.htm)

GetPointDescription(CSPointStringConstants, CSDescriptionConstants)
:::

::: seeAlsoStyle
[IUnitAndFormatSpec[]{#LST7E8D4D91_5}](M_Intergraph_CoordSystems_IUnitAndFormatSpec_ParsePointString.htm)

ParsePointString(CSPointStringConstants, String,
Double[]{#LST7E8D4D91_6}

, Double[]{#LST7E8D4D91_7}

, Double[]{#LST7E8D4D91_8}

)
:::

::: seeAlsoStyle
[IUnitAndFormatSpec[]{#LST7E8D4D91_9}](M_Intergraph_CoordSystems_IUnitAndFormatSpec_ParseValueString.htm)

ParseValueString(CSValueStringConstants, String,
Double[]{#LST7E8D4D91_10}

)
:::
:::::::::
:::::::::::::::::::::::::::::
::::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
