::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  CoordSystem[]{#LST232FD26C_0}
  ICoordSystem[]{#LST232FD26C_1}
  SetVertResByHeightVal Method

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Sets the vertical storage resolution in reference to a height above the
surface of the Earth.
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
void ICoordSystem.SetVertResByHeightVal(
    double magnitude,
    string unitString
)
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Private Sub SetVertResByHeightVal ( 
    magnitude As Double,
    unitString As String
) Implements ICoordSystem.SetVertResByHeightVal
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private:
virtual void SetVertResByHeightVal(
    double magnitude, 
    String^ unitString
) sealed = ICoordSystem::SetVertResByHeightVal
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private abstract SetVertResByHeightVal : 
        magnitude : float * 
        unitString : string -> unit 
private override SetVertResByHeightVal : 
        magnitude : float * 
        unitString : string -> unit 
```
:::
:::::::::
:::::::::::::::

#### Parameters {#parameters .subHeading}

[magnitude]{.parameter}
:   Type: [System[]{#LST232FD26C_2}](https://docs.microsoft.com/dotnet/api/system.double){target="_blank"}
    Double\
    Magnitude of the vertical storage resolution. This value must be
    greater than 0.0.

[unitString]{.parameter}
:   Type: [System[]{#LST232FD26C_3}](https://docs.microsoft.com/dotnet/api/system.string){target="_blank"}
    String\
    Unit in which magnitude is expressed.

#### Implements {#implements .subHeading}

[ICoordSystem[]{#LST232FD26C_4}](M_Intergraph_CoordSystems_ICoordSystem_SetVertResByHeightVal.htm)

SetVertResByHeightVal(Double, String)\
::::::::::::::::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
This method requires the magnitude of the height value and the linear
unit name as inputs. This form mimics the natural language describing
data resolution (accuracy), such as the expression \"a tenth of a meter
resolution for the storage of my heights,\" where 0.1 would be the
magnitude and \"m\" would be the unit.

For coordinate systems with projected or geographic base storage types,
the vertical storage resolution directly affects the scaling of the
Z-storage dimension. For a coordinate system with a geocentric base
storage type, the vertical storage resolution does not directly affect
the scaling of the Z-storage dimension. Instead, it is an indicator of
the accuracy and resolution of the heights generated from geocentric (X,
Y, and Z) data locations.

For coordinate systems with projected or geographic base storage types,
changing the vertical storage resolution after coordinate data has been
collected for persistent storage invalidates subsequent coordinate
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
[ICoordSystem[]{#LST232FD26C_5}](M_Intergraph_CoordSystems_ICoordSystem_GetHorizResByAngAlongGroundVal.htm)

GetHorizResByAngAlongGroundVal(Double[]{#LST232FD26C_6}

, String[]{#LST232FD26C_7}

)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LST232FD26C_8}](M_Intergraph_CoordSystems_ICoordSystem_GetHorizResByGroundDistVal.htm)

GetHorizResByGroundDistVal(Double[]{#LST232FD26C_9}

, String[]{#LST232FD26C_10}

)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LST232FD26C_11}](M_Intergraph_CoordSystems_ICoordSystem_GetHorizResByPaperDistVal.htm)

GetHorizResByPaperDistVal(Double[]{#LST232FD26C_12}

, String[]{#LST232FD26C_13}

)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LST232FD26C_14}](M_Intergraph_CoordSystems_ICoordSystem_GetVertResByHeightVal.htm)

GetVertResByHeightVal(Double[]{#LST232FD26C_15}

, String[]{#LST232FD26C_16}

)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LST232FD26C_17}](M_Intergraph_CoordSystems_ICoordSystem_GetVertResByPaperHeightVal.htm)

GetVertResByPaperHeightVal(Double[]{#LST232FD26C_18}

, String[]{#LST232FD26C_19}

)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LST232FD26C_20}](M_Intergraph_CoordSystems_ICoordSystem_SetHorizResByAngAlongGroundVal.htm)

SetHorizResByAngAlongGroundVal(Double, String)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LST232FD26C_21}](M_Intergraph_CoordSystems_ICoordSystem_SetHorizResByGroundDistVal.htm)

SetHorizResByGroundDistVal(Double, String)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LST232FD26C_22}](M_Intergraph_CoordSystems_ICoordSystem_SetHorizResByPaperDistVal.htm)

SetHorizResByPaperDistVal(Double, String)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LST232FD26C_23}](M_Intergraph_CoordSystems_ICoordSystem_SetVertResByPaperHeightVal.htm)

SetVertResByPaperHeightVal(Double, String)
:::
::::::::::::::
::::::::::::::::::::::::::::::::::
:::::::::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
