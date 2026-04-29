::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  CoordSystem[]{#LSTD5AA5C69_0}
  MonikerToEPSGCode Method

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Transcodes the CRS moniker string describing a
[CoordSystem](T_Intergraph_CoordSystems_CoordSystem.htm) Object to a
single EPSG Coordinate Reference System code, if possible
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
public static int MonikerToEPSGCode(
    string moniker,
    ref bool swapAxesIfNecessary,
    bool horizontalCSOnly = true
)
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Public Shared Function MonikerToEPSGCode ( 
    moniker As String,
    ByRef swapAxesIfNecessary As Boolean,
    Optional horizontalCSOnly As Boolean = true
) As Integer
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
public:
static int MonikerToEPSGCode(
    String^ moniker, 
    bool% swapAxesIfNecessary, 
    bool horizontalCSOnly = true
)
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
static member MonikerToEPSGCode : 
        moniker : string * 
        swapAxesIfNecessary : bool byref * 
        ?horizontalCSOnly : bool 
(* Defaults:
        let _horizontalCSOnly = defaultArg horizontalCSOnly true
*)
-> int 
```
:::
:::::::::
:::::::::::::::

#### Parameters {#parameters .subHeading}

[moniker]{.parameter}
:   Type: [System[]{#LSTD5AA5C69_1}](https://docs.microsoft.com/dotnet/api/system.string){target="_blank"}
    String\
    A valid and fully formed GeoKey moniker string.

[swapAxesIfNecessary]{.parameter}
:   Type: [System[]{#LSTD5AA5C69_2}](https://docs.microsoft.com/dotnet/api/system.boolean){target="_blank"}
    Boolean[]{#LSTD5AA5C69_3}
    \
    An in/out boolean value. As input, it indicates whether the
    horizontal axes of the CRS represented by the moniker should be
    swapped from the conventional order ((x,y), (East, North), (Lon,
    Lat), etc.) when necessary to allow a matching EPSG CRS code to be
    found. When this parameter is input as [true]{.code} then, on
    output, it represents whether the axes were actually swapped
    ([true]{.code}) to find the returned EPSG CRS code or not swapped
    ([false]{.code}). If a match can be found without swapping,
    [false]{.code} will be returned.

[horizontalCSOnly]{.parameter} (Optional)
:   Type: [System[]{#LSTD5AA5C69_4}](https://docs.microsoft.com/dotnet/api/system.boolean){target="_blank"}
    Boolean\
    An optional boolean value indicating whether an attempt should be
    made to transcode the entire moniker ([false]{.code}) or to
    transcode only the horizontal coordinate reference system present in
    the moniker ([true]{.code} - the default). Note that when the
    moniker contains a GTCitation GeoKey that names the defining CRS
    code this parameter will not be needed to determine the returned
    EPSG CRS code value.

#### Return Value {#return-value .subHeading}

Type: [Int32](https://docs.microsoft.com/dotnet/api/system.int32){target="_blank"}\
An integer EPSG CRS code. If it is not possible to transcode the moniker
into an EPSG CRS code, 0 will be returned.
::::::::::::::::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
If the given moniker string contains a GTCitation GeoKey that names the
defining CRS code in the form: \"EPSG CRS = \[epsgCode\]\", then that
code value will be assumed correct and returned as the output value. In
that case, the **horizontalCSOnly** parameter will not be used to
calculate the return value; however, if the **swapAxesIfNecessary**
parameter is input as [true]{.code} it will be updated as though the
GTCitation value had not been provided. This allows callers to continue
the practice of calling this routine to determine the axis-ordering of
the EPSG CRS code, provided that the moniker uses CCS-conventional
axis-ordering.

The **swapAxesIfNecessary** parameter is only relevant when the
axis-ordering of the horizontal CRS of the moniker is conventional
((x,y), (East, North), (Lon, Lat), etc.) and thus might require swapping
to match a non-conventional-order EPSG CRS code. For example, a moniker
representing a Geographic CRS with (Lat, Lon) axis-ordering will not
require that its axes be swapped to (Lon, Lat) to find a matching EPSG
CRS code (virtually all EPSG Geographic CRS have a (Lat, Lon) code
available), so if the paramter value is input as [true]{.code} it will
be returned with the value [false]{.code}.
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
[CoordSystem[]{#LSTD5AA5C69_5}](M_Intergraph_CoordSystems_CoordSystem_MonikerFromEPSGCode.htm)

MonikerFromEPSGCode(Int32, Boolean[]{#LSTD5AA5C69_6}

)
:::
::::::
::::::::::::::::::::::::::
:::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
