::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::::::::::::::::::::::::::: pageBody
::::::::::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  CoordSystem[]{#LSTEDACC95D_0}
  ICoordSystem[]{#LSTEDACC95D_1}
  GetApproxHorizDataCenterAsGeogPntVal Method

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Returns the approximate horizontal data center as a geographic point.
This point is returned as double values for the geographic point\'s
longitude and latitude.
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
void ICoordSystem.GetApproxHorizDataCenterAsGeogPntVal(
    out double longitude,
    out double latitude
)
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Private Sub GetApproxHorizDataCenterAsGeogPntVal ( 
    <OutAttribute> ByRef longitude As Double,
    <OutAttribute> ByRef latitude As Double
) Implements ICoordSystem.GetApproxHorizDataCenterAsGeogPntVal
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private:
virtual void GetApproxHorizDataCenterAsGeogPntVal(
    [OutAttribute] double% longitude, 
    [OutAttribute] double% latitude
) sealed = ICoordSystem::GetApproxHorizDataCenterAsGeogPntVal
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private abstract GetApproxHorizDataCenterAsGeogPntVal : 
        longitude : float byref * 
        latitude : float byref -> unit 
private override GetApproxHorizDataCenterAsGeogPntVal : 
        longitude : float byref * 
        latitude : float byref -> unit 
```
:::
:::::::::
:::::::::::::::

#### Parameters {#parameters .subHeading}

[longitude]{.parameter}
:   Type: [System[]{#LSTEDACC95D_2}](https://docs.microsoft.com/dotnet/api/system.double){target="_blank"}
    Double[]{#LSTEDACC95D_3}
    \
    Longitude of approximate horizontal data center (in radians).

[latitude]{.parameter}
:   Type: [System[]{#LSTEDACC95D_4}](https://docs.microsoft.com/dotnet/api/system.double){target="_blank"}
    Double[]{#LSTEDACC95D_5}
    \
    Latitude of approximate horizontal data center (in radians).

#### Implements {#implements .subHeading}

[ICoordSystem[]{#LSTEDACC95D_6}](M_Intergraph_CoordSystems_ICoordSystem_GetApproxHorizDataCenterAsGeogPntVal.htm)

GetApproxHorizDataCenterAsGeogPntVal(Double[]{#LSTEDACC95D_7}

, Double[]{#LSTEDACC95D_8}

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
For more information on formatting and parsing geographic longitude and
latitude values see the
[IUnitAndFormatSpec](T_Intergraph_CoordSystems_IUnitAndFormatSpec.htm)
interface.
:::

::: {#seeAlsoSection .collapsibleAreaRegion}
[![](../icons/SectionExpanded.png){#ID3RBToggle .collapseToggle}See
Also]{.collapsibleRegionTitle onclick="SectionExpandCollapse('ID3RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID3RB', event)"
tabindex="0"}
:::

::::::::::::: {#ID3RBSection .collapsibleSection}
#### Reference {#reference .subHeading}

::: seeAlsoStyle
[CoordSystem Class](T_Intergraph_CoordSystems_CoordSystem.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LSTEDACC95D_9}](P_Intergraph_CoordSystems_ICoordSystem_ApproxVertDataCenterAsHeightVal.htm)

ApproxVertDataCenterAsHeightVal
:::

::: seeAlsoStyle
[ICoordSystem[]{#LSTEDACC95D_10}](M_Intergraph_CoordSystems_ICoordSystem_GetApprox3DimDataCenterAsGeocPntVal.htm)

GetApprox3DimDataCenterAsGeocPntVal(Double[]{#LSTEDACC95D_11}

, Double[]{#LSTEDACC95D_12}

, Double[]{#LSTEDACC95D_13}

)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LSTEDACC95D_14}](M_Intergraph_CoordSystems_ICoordSystem_GetApproxHorizDataCenterAsPaperPntVal.htm)

GetApproxHorizDataCenterAsPaperPntVal(Double[]{#LSTEDACC95D_15}

, Double[]{#LSTEDACC95D_16}

)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LSTEDACC95D_17}](M_Intergraph_CoordSystems_ICoordSystem_GetApproxHorizDataCenterAsProjPntVal.htm)

GetApproxHorizDataCenterAsProjPntVal(Double[]{#LSTEDACC95D_18}

, Double[]{#LSTEDACC95D_19}

)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LSTEDACC95D_20}](M_Intergraph_CoordSystems_ICoordSystem_SetApprox3DimDataCenterAsGeocPntVal.htm)

SetApprox3DimDataCenterAsGeocPntVal(Double, Double, Double)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LSTEDACC95D_21}](M_Intergraph_CoordSystems_ICoordSystem_SetApproxHorizDataCenterAsGeogPntVal.htm)

SetApproxHorizDataCenterAsGeogPntVal(Double, Double)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LSTEDACC95D_22}](M_Intergraph_CoordSystems_ICoordSystem_SetApproxHorizDataCenterAsPaperPntVal.htm)

SetApproxHorizDataCenterAsPaperPntVal(Double, Double)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LSTEDACC95D_23}](M_Intergraph_CoordSystems_ICoordSystem_SetApproxHorizDataCenterAsProjPntVal.htm)

SetApproxHorizDataCenterAsProjPntVal(Double, Double)
:::
:::::::::::::
:::::::::::::::::::::::::::::::::
::::::::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
