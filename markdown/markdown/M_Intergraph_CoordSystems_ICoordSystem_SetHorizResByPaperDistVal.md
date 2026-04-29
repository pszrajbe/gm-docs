::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  ICoordSystem[]{#LST67DCB8CF_0}
  SetHorizResByPaperDistVal Method

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Sets the horizontal storage resolution as a distance on the paper plane
scaled from the projection plane which models the surface of the Earth.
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
void SetHorizResByPaperDistVal(
    double magnitude,
    string unitString
)
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Sub SetHorizResByPaperDistVal ( 
    magnitude As Double,
    unitString As String
)
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
void SetHorizResByPaperDistVal(
    double magnitude, 
    String^ unitString
)
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
abstract SetHorizResByPaperDistVal : 
        magnitude : float * 
        unitString : string -> unit 
```
:::
:::::::::
:::::::::::::::

#### Parameters {#parameters .subHeading}

[magnitude]{.parameter}
:   Type: [System[]{#LST67DCB8CF_1}](https://docs.microsoft.com/dotnet/api/system.double){target="_blank"}
    Double\
    Magnitude of the horizontal storage resolution. This value must be
    greater than 0.0.

[unitString]{.parameter}
:   Type: [System[]{#LST67DCB8CF_2}](https://docs.microsoft.com/dotnet/api/system.string){target="_blank"}
    String\
    Unit in which magnitude is expressed.
::::::::::::::::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
This method requires the magnitude of the linear distance and the linear
unit name as inputs. This form mimics the natural language describing
data resolution (accuracy), such as the expression \"a 100th of an inch
resolution (resolution of my digitizer board),\" where 0.01 would be the
magnitude and \"in\" would be the unit.

For the projected and geographic base storage types, horizontal storage
resolution directly affects the uniform scaling of the X and Y storage
dimensions. For the geocentric base storage type, horizontal storage
resolution directly affects the uniform scaling of the X, Y, and Z
storage dimensions.

Changing the horizontal storage resolution after coordinate data has
been collected for persistent storage invalidates subsequent coordinate
system operations and many operations dependent on the coordinate system
(such as measurement).
:::

::: {#seeAlsoSection .collapsibleAreaRegion}
[![](../icons/SectionExpanded.png){#ID3RBToggle .collapseToggle}See
Also]{.collapsibleRegionTitle onclick="SectionExpandCollapse('ID3RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID3RB', event)"
tabindex="0"}
:::

:::::::::::::: {#ID3RBSection .collapsibleSection}
#### Reference {#reference .subHeading}

::: seeAlsoStyle
[ICoordSystem Interface](T_Intergraph_CoordSystems_ICoordSystem.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LST67DCB8CF_3}](M_Intergraph_CoordSystems_ICoordSystem_GetHorizResByAngAlongGroundVal.htm)

GetHorizResByAngAlongGroundVal(Double[]{#LST67DCB8CF_4}

, String[]{#LST67DCB8CF_5}

)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LST67DCB8CF_6}](M_Intergraph_CoordSystems_ICoordSystem_GetHorizResByGroundDistVal.htm)

GetHorizResByGroundDistVal(Double[]{#LST67DCB8CF_7}

, String[]{#LST67DCB8CF_8}

)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LST67DCB8CF_9}](M_Intergraph_CoordSystems_ICoordSystem_GetHorizResByPaperDistVal.htm)

GetHorizResByPaperDistVal(Double[]{#LST67DCB8CF_10}

, String[]{#LST67DCB8CF_11}

)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LST67DCB8CF_12}](M_Intergraph_CoordSystems_ICoordSystem_GetVertResByHeightVal.htm)

GetVertResByHeightVal(Double[]{#LST67DCB8CF_13}

, String[]{#LST67DCB8CF_14}

)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LST67DCB8CF_15}](M_Intergraph_CoordSystems_ICoordSystem_GetVertResByPaperHeightVal.htm)

GetVertResByPaperHeightVal(Double[]{#LST67DCB8CF_16}

, String[]{#LST67DCB8CF_17}

)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LST67DCB8CF_18}](M_Intergraph_CoordSystems_ICoordSystem_SetHorizResByAngAlongGroundVal.htm)

SetHorizResByAngAlongGroundVal(Double, String)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LST67DCB8CF_19}](M_Intergraph_CoordSystems_ICoordSystem_SetHorizResByGroundDistVal.htm)

SetHorizResByGroundDistVal(Double, String)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LST67DCB8CF_20}](M_Intergraph_CoordSystems_ICoordSystem_SetVertResByHeightVal.htm)

SetVertResByHeightVal(Double, String)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LST67DCB8CF_21}](M_Intergraph_CoordSystems_ICoordSystem_SetVertResByPaperHeightVal.htm)

SetVertResByPaperHeightVal(Double, String)
:::
::::::::::::::
::::::::::::::::::::::::::::::::::
:::::::::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
