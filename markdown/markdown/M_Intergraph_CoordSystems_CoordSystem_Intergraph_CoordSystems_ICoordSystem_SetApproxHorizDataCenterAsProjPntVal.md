::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::::::::::::::::::::::::::: pageBody
::::::::::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  CoordSystem[]{#LST8ED9B4BC_0}
  ICoordSystem[]{#LST8ED9B4BC_1}
  SetApproxHorizDataCenterAsProjPntVal Method

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Sets the approximate horizontal data center using a projection point.
This method requires values for the projection point\'s X and Y
coordinates as inputs.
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
void ICoordSystem.SetApproxHorizDataCenterAsProjPntVal(
    double projectionX,
    double projectionY
)
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Private Sub SetApproxHorizDataCenterAsProjPntVal ( 
    projectionX As Double,
    projectionY As Double
) Implements ICoordSystem.SetApproxHorizDataCenterAsProjPntVal
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private:
virtual void SetApproxHorizDataCenterAsProjPntVal(
    double projectionX, 
    double projectionY
) sealed = ICoordSystem::SetApproxHorizDataCenterAsProjPntVal
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private abstract SetApproxHorizDataCenterAsProjPntVal : 
        projectionX : float * 
        projectionY : float -> unit 
private override SetApproxHorizDataCenterAsProjPntVal : 
        projectionX : float * 
        projectionY : float -> unit 
```
:::
:::::::::
:::::::::::::::

#### Parameters {#parameters .subHeading}

[projectionX]{.parameter}
:   Type: [System[]{#LST8ED9B4BC_2}](https://docs.microsoft.com/dotnet/api/system.double){target="_blank"}
    Double\
    Projection X coordinate of approximate horizontal data center (in
    meters).

[projectionY]{.parameter}
:   Type: [System[]{#LST8ED9B4BC_3}](https://docs.microsoft.com/dotnet/api/system.double){target="_blank"}
    Double\
    Projection Y coordinate of approximate horizontal data center (in
    meters).

#### Implements {#implements .subHeading}

[ICoordSystem[]{#LST8ED9B4BC_4}](M_Intergraph_CoordSystems_ICoordSystem_SetApproxHorizDataCenterAsProjPntVal.htm)

SetApproxHorizDataCenterAsProjPntVal(Double, Double)\
::::::::::::::::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
One example use of the **SetApproxHorizDataCenterAsProjPntVal** method
might be in the case of geometries constrained to integer storage, where
this method could be used to perform a shift of the data in order for
the approximate horizontal data center to fall at the center of the
integer storage range.

Changing the approximate horizontal data center after coordinate data
has been collected for persistent storage invalidates subsequent
coordinate system operations and many operations dependent on the
coordinate system (such as measurement).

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
[CoordSystem Class](T_Intergraph_CoordSystems_CoordSystem.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LST8ED9B4BC_5}](P_Intergraph_CoordSystems_ICoordSystem_ApproxVertDataCenterAsHeightVal.htm)

ApproxVertDataCenterAsHeightVal
:::

::: seeAlsoStyle
[ICoordSystem[]{#LST8ED9B4BC_6}](M_Intergraph_CoordSystems_ICoordSystem_GetApprox3DimDataCenterAsGeocPntVal.htm)

GetApprox3DimDataCenterAsGeocPntVal(Double[]{#LST8ED9B4BC_7}

, Double[]{#LST8ED9B4BC_8}

, Double[]{#LST8ED9B4BC_9}

)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LST8ED9B4BC_10}](M_Intergraph_CoordSystems_ICoordSystem_GetApproxHorizDataCenterAsGeogPntVal.htm)

GetApproxHorizDataCenterAsGeogPntVal(Double[]{#LST8ED9B4BC_11}

, Double[]{#LST8ED9B4BC_12}

)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LST8ED9B4BC_13}](M_Intergraph_CoordSystems_ICoordSystem_GetApproxHorizDataCenterAsPaperPntVal.htm)

GetApproxHorizDataCenterAsPaperPntVal(Double[]{#LST8ED9B4BC_14}

, Double[]{#LST8ED9B4BC_15}

)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LST8ED9B4BC_16}](M_Intergraph_CoordSystems_ICoordSystem_GetApproxHorizDataCenterAsProjPntVal.htm)

GetApproxHorizDataCenterAsProjPntVal(Double[]{#LST8ED9B4BC_17}

, Double[]{#LST8ED9B4BC_18}

)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LST8ED9B4BC_19}](M_Intergraph_CoordSystems_ICoordSystem_SetApprox3DimDataCenterAsGeocPntVal.htm)

SetApprox3DimDataCenterAsGeocPntVal(Double, Double, Double)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LST8ED9B4BC_20}](M_Intergraph_CoordSystems_ICoordSystem_SetApproxHorizDataCenterAsGeogPntVal.htm)

SetApproxHorizDataCenterAsGeogPntVal(Double, Double)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LST8ED9B4BC_21}](M_Intergraph_CoordSystems_ICoordSystem_SetApproxHorizDataCenterAsPaperPntVal.htm)

SetApproxHorizDataCenterAsPaperPntVal(Double, Double)
:::
:::::::::::::
:::::::::::::::::::::::::::::::::
::::::::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
