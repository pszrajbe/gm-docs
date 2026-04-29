::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::::::::::::::::::::::::::: pageBody
::::::::::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  CoordSystem[]{#LSTB3DD9A51_0}
  ICoordSystem[]{#LSTB3DD9A51_1}
  GetApproxHorizDataCenterAsPaperPntVal Method

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Returns the approximate horizontal data center as a paper point. This
point is returned as double values for the paper point\'s X and Y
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
void ICoordSystem.GetApproxHorizDataCenterAsPaperPntVal(
    out double paperX,
    out double paperY
)
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Private Sub GetApproxHorizDataCenterAsPaperPntVal ( 
    <OutAttribute> ByRef paperX As Double,
    <OutAttribute> ByRef paperY As Double
) Implements ICoordSystem.GetApproxHorizDataCenterAsPaperPntVal
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private:
virtual void GetApproxHorizDataCenterAsPaperPntVal(
    [OutAttribute] double% paperX, 
    [OutAttribute] double% paperY
) sealed = ICoordSystem::GetApproxHorizDataCenterAsPaperPntVal
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private abstract GetApproxHorizDataCenterAsPaperPntVal : 
        paperX : float byref * 
        paperY : float byref -> unit 
private override GetApproxHorizDataCenterAsPaperPntVal : 
        paperX : float byref * 
        paperY : float byref -> unit 
```
:::
:::::::::
:::::::::::::::

#### Parameters {#parameters .subHeading}

[paperX]{.parameter}
:   Type: [System[]{#LSTB3DD9A51_2}](https://docs.microsoft.com/dotnet/api/system.double){target="_blank"}
    Double[]{#LSTB3DD9A51_3}
    \
    Paper X coordinate of approximate horizontal data center (in
    meters).

[paperY]{.parameter}
:   Type: [System[]{#LSTB3DD9A51_4}](https://docs.microsoft.com/dotnet/api/system.double){target="_blank"}
    Double[]{#LSTB3DD9A51_5}
    \
    Paper Y coordinate of approximate horizontal data center (in
    meters).

#### Implements {#implements .subHeading}

[ICoordSystem[]{#LSTB3DD9A51_6}](M_Intergraph_CoordSystems_ICoordSystem_GetApproxHorizDataCenterAsPaperPntVal.htm)

GetApproxHorizDataCenterAsPaperPntVal(Double[]{#LSTB3DD9A51_7}

, Double[]{#LSTB3DD9A51_8}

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
For more information on formatting and parsing paper X and Y values see
the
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
[ICoordSystem[]{#LSTB3DD9A51_9}](P_Intergraph_CoordSystems_ICoordSystem_ApproxVertDataCenterAsHeightVal.htm)

ApproxVertDataCenterAsHeightVal
:::

::: seeAlsoStyle
[ICoordSystem[]{#LSTB3DD9A51_10}](M_Intergraph_CoordSystems_ICoordSystem_GetApprox3DimDataCenterAsGeocPntVal.htm)

GetApprox3DimDataCenterAsGeocPntVal(Double[]{#LSTB3DD9A51_11}

, Double[]{#LSTB3DD9A51_12}

, Double[]{#LSTB3DD9A51_13}

)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LSTB3DD9A51_14}](M_Intergraph_CoordSystems_ICoordSystem_GetApproxHorizDataCenterAsGeogPntVal.htm)

GetApproxHorizDataCenterAsGeogPntVal(Double[]{#LSTB3DD9A51_15}

, Double[]{#LSTB3DD9A51_16}

)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LSTB3DD9A51_17}](M_Intergraph_CoordSystems_ICoordSystem_GetApproxHorizDataCenterAsProjPntVal.htm)

GetApproxHorizDataCenterAsProjPntVal(Double[]{#LSTB3DD9A51_18}

, Double[]{#LSTB3DD9A51_19}

)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LSTB3DD9A51_20}](M_Intergraph_CoordSystems_ICoordSystem_SetApprox3DimDataCenterAsGeocPntVal.htm)

SetApprox3DimDataCenterAsGeocPntVal(Double, Double, Double)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LSTB3DD9A51_21}](M_Intergraph_CoordSystems_ICoordSystem_SetApproxHorizDataCenterAsGeogPntVal.htm)

SetApproxHorizDataCenterAsGeogPntVal(Double, Double)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LSTB3DD9A51_22}](M_Intergraph_CoordSystems_ICoordSystem_SetApproxHorizDataCenterAsPaperPntVal.htm)

SetApproxHorizDataCenterAsPaperPntVal(Double, Double)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LSTB3DD9A51_23}](M_Intergraph_CoordSystems_ICoordSystem_SetApproxHorizDataCenterAsProjPntVal.htm)

SetApproxHorizDataCenterAsProjPntVal(Double, Double)
:::
:::::::::::::
:::::::::::::::::::::::::::::::::
::::::::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
