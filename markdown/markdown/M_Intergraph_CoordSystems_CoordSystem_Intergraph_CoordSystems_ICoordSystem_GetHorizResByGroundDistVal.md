::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  CoordSystem[]{#LSTE533564A_0}
  ICoordSystem[]{#LSTE533564A_1}
  GetHorizResByGroundDistVal Method

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Returns the horizontal storage resolution as a distance on the unscaled
projection plane that models the surface of the Earth (\"Ground
distance\").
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
void ICoordSystem.GetHorizResByGroundDistVal(
    out double magnitude,
    out string unitString
)
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Private Sub GetHorizResByGroundDistVal ( 
    <OutAttribute> ByRef magnitude As Double,
    <OutAttribute> ByRef unitString As String
) Implements ICoordSystem.GetHorizResByGroundDistVal
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private:
virtual void GetHorizResByGroundDistVal(
    [OutAttribute] double% magnitude, 
    [OutAttribute] String^% unitString
) sealed = ICoordSystem::GetHorizResByGroundDistVal
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private abstract GetHorizResByGroundDistVal : 
        magnitude : float byref * 
        unitString : string byref -> unit 
private override GetHorizResByGroundDistVal : 
        magnitude : float byref * 
        unitString : string byref -> unit 
```
:::
:::::::::
:::::::::::::::

#### Parameters {#parameters .subHeading}

[magnitude]{.parameter}
:   Type: [System[]{#LSTE533564A_2}](https://docs.microsoft.com/dotnet/api/system.double){target="_blank"}
    Double[]{#LSTE533564A_3}
    \
    Magnitude of the horizontal storage resolution.

[unitString]{.parameter}
:   Type: [System[]{#LSTE533564A_4}](https://docs.microsoft.com/dotnet/api/system.string){target="_blank"}
    String[]{#LSTE533564A_5}
    \
    Unit in which magnitude is expressed.

#### Implements {#implements .subHeading}

[ICoordSystem[]{#LSTE533564A_6}](M_Intergraph_CoordSystems_ICoordSystem_GetHorizResByGroundDistVal.htm)

GetHorizResByGroundDistVal(Double[]{#LSTE533564A_7}

, String[]{#LSTE533564A_8}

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
The resolution is returned as two components: magnitude and unit. This
form mimics the natural language describing data resolution (accuracy),
such as the expression \"half a centimeter resolution,\" where 0.5 would
be the magnitude and \"cm\" would be the unit.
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
[ICoordSystem[]{#LSTE533564A_9}](M_Intergraph_CoordSystems_ICoordSystem_GetHorizResByAngAlongGroundVal.htm)

GetHorizResByAngAlongGroundVal(Double[]{#LSTE533564A_10}

, String[]{#LSTE533564A_11}

)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LSTE533564A_12}](M_Intergraph_CoordSystems_ICoordSystem_GetHorizResByPaperDistVal.htm)

GetHorizResByPaperDistVal(Double[]{#LSTE533564A_13}

, String[]{#LSTE533564A_14}

)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LSTE533564A_15}](M_Intergraph_CoordSystems_ICoordSystem_GetVertResByHeightVal.htm)

GetVertResByHeightVal(Double[]{#LSTE533564A_16}

, String[]{#LSTE533564A_17}

)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LSTE533564A_18}](M_Intergraph_CoordSystems_ICoordSystem_GetVertResByPaperHeightVal.htm)

GetVertResByPaperHeightVal(Double[]{#LSTE533564A_19}

, String[]{#LSTE533564A_20}

)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LSTE533564A_21}](M_Intergraph_CoordSystems_ICoordSystem_SetHorizResByAngAlongGroundVal.htm)

SetHorizResByAngAlongGroundVal(Double, String)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LSTE533564A_22}](M_Intergraph_CoordSystems_ICoordSystem_SetHorizResByGroundDistVal.htm)

SetHorizResByGroundDistVal(Double, String)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LSTE533564A_23}](M_Intergraph_CoordSystems_ICoordSystem_SetHorizResByPaperDistVal.htm)

SetHorizResByPaperDistVal(Double, String)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LSTE533564A_24}](M_Intergraph_CoordSystems_ICoordSystem_SetVertResByHeightVal.htm)

SetVertResByHeightVal(Double, String)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LSTE533564A_25}](M_Intergraph_CoordSystems_ICoordSystem_SetVertResByPaperHeightVal.htm)

SetVertResByPaperHeightVal(Double, String)
:::
::::::::::::::
::::::::::::::::::::::::::::::::::
:::::::::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
