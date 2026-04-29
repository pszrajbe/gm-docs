::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::::::::::::::::::::::::::: pageBody
::::::::::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  ICoordSystem[]{#LST11924B81_0}
  GetApproxHorizDataCenterAsProjPntVal Method

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Returns the approximate horizontal data center as a projection point.
This point is returned as double values for the projection point\'s X
and Y coordinates.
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
void GetApproxHorizDataCenterAsProjPntVal(
    out double projectionX,
    out double projectionY
)
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Sub GetApproxHorizDataCenterAsProjPntVal ( 
    <OutAttribute> ByRef projectionX As Double,
    <OutAttribute> ByRef projectionY As Double
)
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
void GetApproxHorizDataCenterAsProjPntVal(
    [OutAttribute] double% projectionX, 
    [OutAttribute] double% projectionY
)
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
abstract GetApproxHorizDataCenterAsProjPntVal : 
        projectionX : float byref * 
        projectionY : float byref -> unit 
```
:::
:::::::::
:::::::::::::::

#### Parameters {#parameters .subHeading}

[projectionX]{.parameter}
:   Type: [System[]{#LST11924B81_1}](https://docs.microsoft.com/dotnet/api/system.double){target="_blank"}
    Double[]{#LST11924B81_2}
    \
    Projection X coordinate of approximate horizontal data center (in
    meters).

[projectionY]{.parameter}
:   Type: [System[]{#LST11924B81_3}](https://docs.microsoft.com/dotnet/api/system.double){target="_blank"}
    Double[]{#LST11924B81_4}
    \
    Projection Y coordinate of approximate horizontal data center (in
    meters).
::::::::::::::::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
For more information on formatting and parsing projection X and Y values
see the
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
[ICoordSystem Interface](T_Intergraph_CoordSystems_ICoordSystem.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LST11924B81_5}](P_Intergraph_CoordSystems_ICoordSystem_ApproxVertDataCenterAsHeightVal.htm)

ApproxVertDataCenterAsHeightVal
:::

::: seeAlsoStyle
[ICoordSystem[]{#LST11924B81_6}](M_Intergraph_CoordSystems_ICoordSystem_GetApprox3DimDataCenterAsGeocPntVal.htm)

GetApprox3DimDataCenterAsGeocPntVal(Double[]{#LST11924B81_7}

, Double[]{#LST11924B81_8}

, Double[]{#LST11924B81_9}

)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LST11924B81_10}](M_Intergraph_CoordSystems_ICoordSystem_GetApproxHorizDataCenterAsGeogPntVal.htm)

GetApproxHorizDataCenterAsGeogPntVal(Double[]{#LST11924B81_11}

, Double[]{#LST11924B81_12}

)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LST11924B81_13}](M_Intergraph_CoordSystems_ICoordSystem_GetApproxHorizDataCenterAsPaperPntVal.htm)

GetApproxHorizDataCenterAsPaperPntVal(Double[]{#LST11924B81_14}

, Double[]{#LST11924B81_15}

)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LST11924B81_16}](M_Intergraph_CoordSystems_ICoordSystem_SetApprox3DimDataCenterAsGeocPntVal.htm)

SetApprox3DimDataCenterAsGeocPntVal(Double, Double, Double)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LST11924B81_17}](M_Intergraph_CoordSystems_ICoordSystem_SetApproxHorizDataCenterAsGeogPntVal.htm)

SetApproxHorizDataCenterAsGeogPntVal(Double, Double)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LST11924B81_18}](M_Intergraph_CoordSystems_ICoordSystem_SetApproxHorizDataCenterAsPaperPntVal.htm)

SetApproxHorizDataCenterAsPaperPntVal(Double, Double)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LST11924B81_19}](M_Intergraph_CoordSystems_ICoordSystem_SetApproxHorizDataCenterAsProjPntVal.htm)

SetApproxHorizDataCenterAsProjPntVal(Double, Double)
:::
:::::::::::::
:::::::::::::::::::::::::::::::::
::::::::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
