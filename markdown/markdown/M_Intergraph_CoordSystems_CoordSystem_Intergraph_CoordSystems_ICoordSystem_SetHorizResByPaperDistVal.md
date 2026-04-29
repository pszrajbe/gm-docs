::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  CoordSystem[]{#LST90A0CBB_0}
  ICoordSystem[]{#LST90A0CBB_1}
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
void ICoordSystem.SetHorizResByPaperDistVal(
    double magnitude,
    string unitString
)
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Private Sub SetHorizResByPaperDistVal ( 
    magnitude As Double,
    unitString As String
) Implements ICoordSystem.SetHorizResByPaperDistVal
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private:
virtual void SetHorizResByPaperDistVal(
    double magnitude, 
    String^ unitString
) sealed = ICoordSystem::SetHorizResByPaperDistVal
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private abstract SetHorizResByPaperDistVal : 
        magnitude : float * 
        unitString : string -> unit 
private override SetHorizResByPaperDistVal : 
        magnitude : float * 
        unitString : string -> unit 
```
:::
:::::::::
:::::::::::::::

#### Parameters {#parameters .subHeading}

[magnitude]{.parameter}
:   Type: [System[]{#LST90A0CBB_2}](https://docs.microsoft.com/dotnet/api/system.double){target="_blank"}
    Double\
    Magnitude of the horizontal storage resolution. This value must be
    greater than 0.0.

[unitString]{.parameter}
:   Type: [System[]{#LST90A0CBB_3}](https://docs.microsoft.com/dotnet/api/system.string){target="_blank"}
    String\
    Unit in which magnitude is expressed.

#### Implements {#implements .subHeading}

[ICoordSystem[]{#LST90A0CBB_4}](M_Intergraph_CoordSystems_ICoordSystem_SetHorizResByPaperDistVal.htm)

SetHorizResByPaperDistVal(Double, String)\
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
[CoordSystem Class](T_Intergraph_CoordSystems_CoordSystem.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LST90A0CBB_5}](M_Intergraph_CoordSystems_ICoordSystem_GetHorizResByAngAlongGroundVal.htm)

GetHorizResByAngAlongGroundVal(Double[]{#LST90A0CBB_6}

, String[]{#LST90A0CBB_7}

)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LST90A0CBB_8}](M_Intergraph_CoordSystems_ICoordSystem_GetHorizResByGroundDistVal.htm)

GetHorizResByGroundDistVal(Double[]{#LST90A0CBB_9}

, String[]{#LST90A0CBB_10}

)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LST90A0CBB_11}](M_Intergraph_CoordSystems_ICoordSystem_GetHorizResByPaperDistVal.htm)

GetHorizResByPaperDistVal(Double[]{#LST90A0CBB_12}

, String[]{#LST90A0CBB_13}

)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LST90A0CBB_14}](M_Intergraph_CoordSystems_ICoordSystem_GetVertResByHeightVal.htm)

GetVertResByHeightVal(Double[]{#LST90A0CBB_15}

, String[]{#LST90A0CBB_16}

)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LST90A0CBB_17}](M_Intergraph_CoordSystems_ICoordSystem_GetVertResByPaperHeightVal.htm)

GetVertResByPaperHeightVal(Double[]{#LST90A0CBB_18}

, String[]{#LST90A0CBB_19}

)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LST90A0CBB_20}](M_Intergraph_CoordSystems_ICoordSystem_SetHorizResByAngAlongGroundVal.htm)

SetHorizResByAngAlongGroundVal(Double, String)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LST90A0CBB_21}](M_Intergraph_CoordSystems_ICoordSystem_SetHorizResByGroundDistVal.htm)

SetHorizResByGroundDistVal(Double, String)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LST90A0CBB_22}](M_Intergraph_CoordSystems_ICoordSystem_SetVertResByHeightVal.htm)

SetVertResByHeightVal(Double, String)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LST90A0CBB_23}](M_Intergraph_CoordSystems_ICoordSystem_SetVertResByPaperHeightVal.htm)

SetVertResByPaperHeightVal(Double, String)
:::
::::::::::::::
::::::::::::::::::::::::::::::::::
:::::::::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
