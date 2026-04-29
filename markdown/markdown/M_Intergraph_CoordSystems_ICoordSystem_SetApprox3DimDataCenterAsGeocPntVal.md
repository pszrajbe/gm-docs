::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::::::::::::::::::::::::::: pageBody
::::::::::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  ICoordSystem[]{#LST96617DC_0}
  SetApprox3DimDataCenterAsGeocPntVal Method

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Sets the approximate 3D data center using a geocentric point. This
method requires values for the geocentric point\'s X, Y, and Z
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
void SetApprox3DimDataCenterAsGeocPntVal(
    double geocentricX,
    double geocentricY,
    double geocentricZ
)
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Sub SetApprox3DimDataCenterAsGeocPntVal ( 
    geocentricX As Double,
    geocentricY As Double,
    geocentricZ As Double
)
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
void SetApprox3DimDataCenterAsGeocPntVal(
    double geocentricX, 
    double geocentricY, 
    double geocentricZ
)
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
abstract SetApprox3DimDataCenterAsGeocPntVal : 
        geocentricX : float * 
        geocentricY : float * 
        geocentricZ : float -> unit 
```
:::
:::::::::
:::::::::::::::

#### Parameters {#parameters .subHeading}

[geocentricX]{.parameter}
:   Type: [System[]{#LST96617DC_1}](https://docs.microsoft.com/dotnet/api/system.double){target="_blank"}
    Double\
    Geocentric X coordinate of approximate 3-D data center (in meters).

[geocentricY]{.parameter}
:   Type: [System[]{#LST96617DC_2}](https://docs.microsoft.com/dotnet/api/system.double){target="_blank"}
    Double\
    Geocentric Y coordinate of approximate 3-D data center (in meters).

[geocentricZ]{.parameter}
:   Type: [System[]{#LST96617DC_3}](https://docs.microsoft.com/dotnet/api/system.double){target="_blank"}
    Double\
    Geocentric Z coordinate of approximate 3-D data center (in meters).
::::::::::::::::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
One example use of the **SetApprox3DimDataCenterAsGeocPntVal** method
might be in the case of geometries constrained to integer storage, where
this method could be used to perform a shift of the data in order for
the approximate 3-D data center to fall at the center of the integer
storage range.

Changing the approximate 3-D data center after coordinate data has been
collected for persistent storage invalidates subsequent coordinate
system operations and many operations dependent on the coordinate system
(such as measurement).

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
[ICoordSystem Interface](T_Intergraph_CoordSystems_ICoordSystem.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LST96617DC_4}](P_Intergraph_CoordSystems_ICoordSystem_ApproxVertDataCenterAsHeightVal.htm)

ApproxVertDataCenterAsHeightVal
:::

::: seeAlsoStyle
[ICoordSystem[]{#LST96617DC_5}](M_Intergraph_CoordSystems_ICoordSystem_GetApprox3DimDataCenterAsGeocPntVal.htm)

GetApprox3DimDataCenterAsGeocPntVal(Double[]{#LST96617DC_6}

, Double[]{#LST96617DC_7}

, Double[]{#LST96617DC_8}

)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LST96617DC_9}](M_Intergraph_CoordSystems_ICoordSystem_GetApproxHorizDataCenterAsGeogPntVal.htm)

GetApproxHorizDataCenterAsGeogPntVal(Double[]{#LST96617DC_10}

, Double[]{#LST96617DC_11}

)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LST96617DC_12}](M_Intergraph_CoordSystems_ICoordSystem_GetApproxHorizDataCenterAsPaperPntVal.htm)

GetApproxHorizDataCenterAsPaperPntVal(Double[]{#LST96617DC_13}

, Double[]{#LST96617DC_14}

)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LST96617DC_15}](M_Intergraph_CoordSystems_ICoordSystem_GetApproxHorizDataCenterAsProjPntVal.htm)

GetApproxHorizDataCenterAsProjPntVal(Double[]{#LST96617DC_16}

, Double[]{#LST96617DC_17}

)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LST96617DC_18}](M_Intergraph_CoordSystems_ICoordSystem_SetApproxHorizDataCenterAsGeogPntVal.htm)

SetApproxHorizDataCenterAsGeogPntVal(Double, Double)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LST96617DC_19}](M_Intergraph_CoordSystems_ICoordSystem_SetApproxHorizDataCenterAsPaperPntVal.htm)

SetApproxHorizDataCenterAsPaperPntVal(Double, Double)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LST96617DC_20}](M_Intergraph_CoordSystems_ICoordSystem_SetApproxHorizDataCenterAsProjPntVal.htm)

SetApproxHorizDataCenterAsProjPntVal(Double, Double)
:::
:::::::::::::
:::::::::::::::::::::::::::::::::
::::::::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
