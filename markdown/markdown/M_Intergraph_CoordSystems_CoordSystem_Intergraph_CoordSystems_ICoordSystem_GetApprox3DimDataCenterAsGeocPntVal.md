::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::::::::::::::::::::::::::: pageBody
::::::::::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  CoordSystem[]{#LST6897210E_0}
  ICoordSystem[]{#LST6897210E_1}
  GetApprox3DimDataCenterAsGeocPntVal Method

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Returns the approximate 3-D data center as a geocentric point. This
point is returned as double values for the X, Y, and Z geocentric
coordinates.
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
void ICoordSystem.GetApprox3DimDataCenterAsGeocPntVal(
    out double geocentricX,
    out double geocentricY,
    out double geocentricZ
)
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Private Sub GetApprox3DimDataCenterAsGeocPntVal ( 
    <OutAttribute> ByRef geocentricX As Double,
    <OutAttribute> ByRef geocentricY As Double,
    <OutAttribute> ByRef geocentricZ As Double
) Implements ICoordSystem.GetApprox3DimDataCenterAsGeocPntVal
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private:
virtual void GetApprox3DimDataCenterAsGeocPntVal(
    [OutAttribute] double% geocentricX, 
    [OutAttribute] double% geocentricY, 
    [OutAttribute] double% geocentricZ
) sealed = ICoordSystem::GetApprox3DimDataCenterAsGeocPntVal
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private abstract GetApprox3DimDataCenterAsGeocPntVal : 
        geocentricX : float byref * 
        geocentricY : float byref * 
        geocentricZ : float byref -> unit 
private override GetApprox3DimDataCenterAsGeocPntVal : 
        geocentricX : float byref * 
        geocentricY : float byref * 
        geocentricZ : float byref -> unit 
```
:::
:::::::::
:::::::::::::::

#### Parameters {#parameters .subHeading}

[geocentricX]{.parameter}
:   Type: [System[]{#LST6897210E_2}](https://docs.microsoft.com/dotnet/api/system.double){target="_blank"}
    Double[]{#LST6897210E_3}
    \
    Geocentric X coordinate of approximate 3-D data center (in meters).

[geocentricY]{.parameter}
:   Type: [System[]{#LST6897210E_4}](https://docs.microsoft.com/dotnet/api/system.double){target="_blank"}
    Double[]{#LST6897210E_5}
    \
    Geocentric Y coordinate of approximate 3-D data center (in meters).

[geocentricZ]{.parameter}
:   Type: [System[]{#LST6897210E_6}](https://docs.microsoft.com/dotnet/api/system.double){target="_blank"}
    Double[]{#LST6897210E_7}
    \
    Geocentric Z coordinate of approximate 3-D data center (in meters).

#### Implements {#implements .subHeading}

[ICoordSystem[]{#LST6897210E_8}](M_Intergraph_CoordSystems_ICoordSystem_GetApprox3DimDataCenterAsGeocPntVal.htm)

GetApprox3DimDataCenterAsGeocPntVal(Double[]{#LST6897210E_9}

, Double[]{#LST6897210E_10}

, Double[]{#LST6897210E_11}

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
For more information on formatting and parsing geocentric X, Y, and Z
values see the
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
[ICoordSystem[]{#LST6897210E_12}](P_Intergraph_CoordSystems_ICoordSystem_ApproxVertDataCenterAsHeightVal.htm)

ApproxVertDataCenterAsHeightVal
:::

::: seeAlsoStyle
[ICoordSystem[]{#LST6897210E_13}](M_Intergraph_CoordSystems_ICoordSystem_GetApproxHorizDataCenterAsGeogPntVal.htm)

GetApproxHorizDataCenterAsGeogPntVal(Double[]{#LST6897210E_14}

, Double[]{#LST6897210E_15}

)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LST6897210E_16}](M_Intergraph_CoordSystems_ICoordSystem_GetApproxHorizDataCenterAsPaperPntVal.htm)

GetApproxHorizDataCenterAsPaperPntVal(Double[]{#LST6897210E_17}

, Double[]{#LST6897210E_18}

)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LST6897210E_19}](M_Intergraph_CoordSystems_ICoordSystem_GetApproxHorizDataCenterAsProjPntVal.htm)

GetApproxHorizDataCenterAsProjPntVal(Double[]{#LST6897210E_20}

, Double[]{#LST6897210E_21}

)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LST6897210E_22}](M_Intergraph_CoordSystems_ICoordSystem_SetApprox3DimDataCenterAsGeocPntVal.htm)

SetApprox3DimDataCenterAsGeocPntVal(Double, Double, Double)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LST6897210E_23}](M_Intergraph_CoordSystems_ICoordSystem_SetApproxHorizDataCenterAsGeogPntVal.htm)

SetApproxHorizDataCenterAsGeogPntVal(Double, Double)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LST6897210E_24}](M_Intergraph_CoordSystems_ICoordSystem_SetApproxHorizDataCenterAsPaperPntVal.htm)

SetApproxHorizDataCenterAsPaperPntVal(Double, Double)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LST6897210E_25}](M_Intergraph_CoordSystems_ICoordSystem_SetApproxHorizDataCenterAsProjPntVal.htm)

SetApproxHorizDataCenterAsProjPntVal(Double, Double)
:::
:::::::::::::
:::::::::::::::::::::::::::::::::
::::::::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
