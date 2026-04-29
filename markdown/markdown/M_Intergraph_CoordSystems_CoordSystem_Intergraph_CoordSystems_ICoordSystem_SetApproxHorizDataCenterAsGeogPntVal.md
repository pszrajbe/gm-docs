::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::::::::::::::::::::::::::: pageBody
::::::::::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  CoordSystem[]{#LSTDAAFFF3F_0}
  ICoordSystem[]{#LSTDAAFFF3F_1}
  SetApproxHorizDataCenterAsGeogPntVal Method

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Sets the approximate horizontal data center using a geographic point.
This method requires values for the geographic point\'s longitude and
latitude as inputs.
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
void ICoordSystem.SetApproxHorizDataCenterAsGeogPntVal(
    double longitude,
    double latitude
)
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Private Sub SetApproxHorizDataCenterAsGeogPntVal ( 
    longitude As Double,
    latitude As Double
) Implements ICoordSystem.SetApproxHorizDataCenterAsGeogPntVal
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private:
virtual void SetApproxHorizDataCenterAsGeogPntVal(
    double longitude, 
    double latitude
) sealed = ICoordSystem::SetApproxHorizDataCenterAsGeogPntVal
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private abstract SetApproxHorizDataCenterAsGeogPntVal : 
        longitude : float * 
        latitude : float -> unit 
private override SetApproxHorizDataCenterAsGeogPntVal : 
        longitude : float * 
        latitude : float -> unit 
```
:::
:::::::::
:::::::::::::::

#### Parameters {#parameters .subHeading}

[longitude]{.parameter}
:   Type: [System[]{#LSTDAAFFF3F_2}](https://docs.microsoft.com/dotnet/api/system.double){target="_blank"}
    Double\
    Longitude of approximate horizontal data center (in radians).

[latitude]{.parameter}
:   Type: [System[]{#LSTDAAFFF3F_3}](https://docs.microsoft.com/dotnet/api/system.double){target="_blank"}
    Double\
    Latitude of approximate horizontal data center (in radians).

#### Implements {#implements .subHeading}

[ICoordSystem[]{#LSTDAAFFF3F_4}](M_Intergraph_CoordSystems_ICoordSystem_SetApproxHorizDataCenterAsGeogPntVal.htm)

SetApproxHorizDataCenterAsGeogPntVal(Double, Double)\
::::::::::::::::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
One example use of the **SetApproxHorizDataCenterAsGeogPntVal** method
might be in the case of geometries constrained to integer storage, where
this method could be used to perform a shift of the data in order for
the approximate horizontal data center to fall at the center of the
integer storage range.

Changing the approximate horizontal data center after coordinate data
has been collected for persistent storage invalidates subsequent
coordinate system operations and many operations dependent on the
coordinate system (such as measurement).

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
[ICoordSystem[]{#LSTDAAFFF3F_5}](P_Intergraph_CoordSystems_ICoordSystem_ApproxVertDataCenterAsHeightVal.htm)

ApproxVertDataCenterAsHeightVal
:::

::: seeAlsoStyle
[ICoordSystem[]{#LSTDAAFFF3F_6}](M_Intergraph_CoordSystems_ICoordSystem_GetApprox3DimDataCenterAsGeocPntVal.htm)

GetApprox3DimDataCenterAsGeocPntVal(Double[]{#LSTDAAFFF3F_7}

, Double[]{#LSTDAAFFF3F_8}

, Double[]{#LSTDAAFFF3F_9}

)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LSTDAAFFF3F_10}](M_Intergraph_CoordSystems_ICoordSystem_GetApproxHorizDataCenterAsGeogPntVal.htm)

GetApproxHorizDataCenterAsGeogPntVal(Double[]{#LSTDAAFFF3F_11}

, Double[]{#LSTDAAFFF3F_12}

)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LSTDAAFFF3F_13}](M_Intergraph_CoordSystems_ICoordSystem_GetApproxHorizDataCenterAsPaperPntVal.htm)

GetApproxHorizDataCenterAsPaperPntVal(Double[]{#LSTDAAFFF3F_14}

, Double[]{#LSTDAAFFF3F_15}

)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LSTDAAFFF3F_16}](M_Intergraph_CoordSystems_ICoordSystem_GetApproxHorizDataCenterAsProjPntVal.htm)

GetApproxHorizDataCenterAsProjPntVal(Double[]{#LSTDAAFFF3F_17}

, Double[]{#LSTDAAFFF3F_18}

)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LSTDAAFFF3F_19}](M_Intergraph_CoordSystems_ICoordSystem_SetApprox3DimDataCenterAsGeocPntVal.htm)

SetApprox3DimDataCenterAsGeocPntVal(Double, Double, Double)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LSTDAAFFF3F_20}](M_Intergraph_CoordSystems_ICoordSystem_SetApproxHorizDataCenterAsPaperPntVal.htm)

SetApproxHorizDataCenterAsPaperPntVal(Double, Double)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LSTDAAFFF3F_21}](M_Intergraph_CoordSystems_ICoordSystem_SetApproxHorizDataCenterAsProjPntVal.htm)

SetApproxHorizDataCenterAsProjPntVal(Double, Double)
:::
:::::::::::::
:::::::::::::::::::::::::::::::::
::::::::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
