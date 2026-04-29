::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  CoordSystem[]{#LST15877323_0}
  MonikerFromEPSGCode Method

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Transcodes a given EPSG Coordinate Reference System code to a CRS
moniker string, if possible.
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
public static string MonikerFromEPSGCode(
    int epsgCode,
    ref bool swapAxesIfNecessary
)
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Public Shared Function MonikerFromEPSGCode ( 
    epsgCode As Integer,
    ByRef swapAxesIfNecessary As Boolean
) As String
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
public:
static String^ MonikerFromEPSGCode(
    int epsgCode, 
    bool% swapAxesIfNecessary
)
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
static member MonikerFromEPSGCode : 
        epsgCode : int * 
        swapAxesIfNecessary : bool byref -> string 
```
:::
:::::::::
:::::::::::::::

#### Parameters {#parameters .subHeading}

[epsgCode]{.parameter}
:   Type: [System[]{#LST15877323_1}](https://docs.microsoft.com/dotnet/api/system.int32){target="_blank"}
    Int32\
    An EPSG CRS code representing a coordinate reference system. This
    method expects the supplied EPSG code to be within the valid range
    according to section 5.9.1 of EPSG guidance note 7.1, i.e., 1024
    thru 32767 and 60000000 thru 69999999 inclusive.

[swapAxesIfNecessary]{.parameter}
:   Type: [System[]{#LST15877323_2}](https://docs.microsoft.com/dotnet/api/system.boolean){target="_blank"}
    Boolean[]{#LST15877323_3}
    \
    An in/out boolean value. As input, it indicates whether the
    horizontal axes of the CRS represented by the EPSG code should be
    swapped from the non-conventional order ((y,x), (North, East), (Lat,
    Lon), etc.) in order to formulate the moniker. When this parameter
    is input as [true]{.code} then, on output, it represents whether the
    axes were actually swapped ([true]{.code}) to formulate the moniker
    or not swapped ([false]{.code}).

#### Return Value {#return-value .subHeading}

Type: [String](https://docs.microsoft.com/dotnet/api/system.string){target="_blank"}\
If an invalid EPSG code is presented to this interface or if some other
internal error occurs, an exception will be thrown. Otherwise, a
non-empty CRS moniker will be returned unless it is not possible to
transcode the moniker from the EPSG code, in which case an empty string
will be returned. When a non-empty moniker is returned, it will contain
a GTCitation GeoKey that names the given CRS code in the form: \"EPSG
CRS = \[epsgCode\]\".
::::::::::::::::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
EPSG CRS codes 60000000 thru 69999999 are deprecated and, although
valid, are currently not supported by this software.

The **swapAxesIfNecessary** parameter is only relevant when the
axis-ordering of the horizontal CRS of the input EPSG CRS code is
non-conventional (e.g., an EPSG code representing a Projected CRS with
(East, North) axis-ordering will not have its axes swapped to (North,
East) in order to formulate a moniker, even if the paramter value is
[true]{.code}).

If the axis-ordering of the horizontal CRS of the input EPSG CRS code is
non-conventional and the **swapAxesIfNecessary** parameter is input as
[false]{.code}, then the moniker produced will also indicate
non-conventional axis- ordering. Such monikers may be valuable as
metadata and may be used as input to the [MonikerToEPSGCode(String,
Boolean[]{#LST15877323_4}](M_Intergraph_CoordSystems_CoordSystem_MonikerToEPSGCode.htm)

, Boolean) method; however, they are not valid as input to the
[FromMoniker(String)](M_Intergraph_CoordSystems_CoordSystem_FromMoniker.htm)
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
[CoordSystem Class](T_Intergraph_CoordSystems_CoordSystem.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::

::: seeAlsoStyle
[CoordSystem[]{#LST15877323_5}](M_Intergraph_CoordSystems_CoordSystem_MonikerToEPSGCode.htm)

MonikerToEPSGCode(String, Boolean[]{#LST15877323_6}

, Boolean)
:::
::::::
::::::::::::::::::::::::::
:::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
