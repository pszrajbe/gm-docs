::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::::::::::::::::::::::: pageBody
::::::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  UnitAndFormatSpec[]{#LST22523A50_0}
  IUnitAndFormatSpec[]{#LST22523A50_1}
  FormatPointString Method

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Formats a specified point to produce a point string. This point string
is expressed in the correct unit type(s) for the given point type.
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
string IUnitAndFormatSpec.FormatPointString(
    CSPointStringConstants pointStringType,
    double x,
    double y,
    double z
)
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Private Function FormatPointString ( 
    pointStringType As CSPointStringConstants,
    x As Double,
    y As Double,
    z As Double
) As String Implements IUnitAndFormatSpec.FormatPointString
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private:
virtual String^ FormatPointString(
    CSPointStringConstants pointStringType, 
    double x, 
    double y, 
    double z
) sealed = IUnitAndFormatSpec::FormatPointString
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private abstract FormatPointString : 
        pointStringType : CSPointStringConstants * 
        x : float * 
        y : float * 
        z : float -> string 
private override FormatPointString : 
        pointStringType : CSPointStringConstants * 
        x : float * 
        y : float * 
        z : float -> string 
```
:::
:::::::::
:::::::::::::::

#### Parameters {#parameters .subHeading}

[pointStringType]{.parameter}
:   Type: [Intergraph.CoordSystems[]{#LST22523A50_2}](T_Intergraph_CoordSystems_CSPointStringConstants.htm)
    CSPointStringConstants\
    Type of point string to format. Range includes all valid
    [CSPointStringConstants](T_Intergraph_CoordSystems_CSPointStringConstants.htm)
    values.

[x]{.parameter}
:   Type: [System[]{#LST22523A50_3}](https://docs.microsoft.com/dotnet/api/system.double){target="_blank"}
    Double\
    X coordinate of point expressed in the appropriate computation base
    unit for the given point type to format.

[y]{.parameter}
:   Type: [System[]{#LST22523A50_4}](https://docs.microsoft.com/dotnet/api/system.double){target="_blank"}
    Double\
    Y coordinate of point expressed in the appropriate computation base
    unit for the given point type to format.

[z]{.parameter}
:   Type: [System[]{#LST22523A50_5}](https://docs.microsoft.com/dotnet/api/system.double){target="_blank"}
    Double\
    Z coordinate of point expressed in the appropriate computation base
    unit for the given point type to format.

#### Return Value {#return-value .subHeading}

Type: [String](https://docs.microsoft.com/dotnet/api/system.string){target="_blank"}\
Point string formatted and expressed in the correct I/O unit(s) for the
type of point.

#### Implements {#implements .subHeading}

[IUnitAndFormatSpec[]{#LST22523A50_6}](M_Intergraph_CoordSystems_IUnitAndFormatSpec_FormatPointString.htm)

FormatPointString(CSPointStringConstants, Double, Double, Double)\
::::::::::::::::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
Unit strings are not appended to or embedded within the point string.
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
[IUnitAndFormatSpec[]{#LST22523A50_7}](M_Intergraph_CoordSystems_IUnitAndFormatSpec_FormatValueString.htm)

FormatValueString(CSValueStringConstants, Double)
:::

::: seeAlsoStyle
[IUnitAndFormatSpec[]{#LST22523A50_8}](M_Intergraph_CoordSystems_IUnitAndFormatSpec_GetPointDescription.htm)

GetPointDescription(CSPointStringConstants, CSDescriptionConstants)
:::

::: seeAlsoStyle
[IUnitAndFormatSpec[]{#LST22523A50_9}](M_Intergraph_CoordSystems_IUnitAndFormatSpec_ParsePointString.htm)

ParsePointString(CSPointStringConstants, String,
Double[]{#LST22523A50_10}

, Double[]{#LST22523A50_11}

, Double[]{#LST22523A50_12}

)
:::

::: seeAlsoStyle
[IUnitAndFormatSpec[]{#LST22523A50_13}](M_Intergraph_CoordSystems_IUnitAndFormatSpec_ParseValueString.htm)

ParseValueString(CSValueStringConstants, String,
Double[]{#LST22523A50_14}

)
:::
:::::::::
:::::::::::::::::::::::::::::
::::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
