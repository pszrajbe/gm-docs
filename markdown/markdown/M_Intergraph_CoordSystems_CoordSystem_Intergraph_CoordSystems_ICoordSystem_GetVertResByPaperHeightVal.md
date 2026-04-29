::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  CoordSystem[]{#LST6F552B99_0}
  ICoordSystem[]{#LST6F552B99_1}
  GetVertResByPaperHeightVal Method

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Returns the vertical storage resolution in reference to a height above
the paper plane scaled from the projection plane which models the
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
void ICoordSystem.GetVertResByPaperHeightVal(
    out double magnitude,
    out string unitString
)
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Private Sub GetVertResByPaperHeightVal ( 
    <OutAttribute> ByRef magnitude As Double,
    <OutAttribute> ByRef unitString As String
) Implements ICoordSystem.GetVertResByPaperHeightVal
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private:
virtual void GetVertResByPaperHeightVal(
    [OutAttribute] double% magnitude, 
    [OutAttribute] String^% unitString
) sealed = ICoordSystem::GetVertResByPaperHeightVal
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private abstract GetVertResByPaperHeightVal : 
        magnitude : float byref * 
        unitString : string byref -> unit 
private override GetVertResByPaperHeightVal : 
        magnitude : float byref * 
        unitString : string byref -> unit 
```
:::
:::::::::
:::::::::::::::

#### Parameters {#parameters .subHeading}

[magnitude]{.parameter}
:   Type: [System[]{#LST6F552B99_2}](https://docs.microsoft.com/dotnet/api/system.double){target="_blank"}
    Double[]{#LST6F552B99_3}
    \
    Magnitude of the vertical storage resolution.

[unitString]{.parameter}
:   Type: [System[]{#LST6F552B99_4}](https://docs.microsoft.com/dotnet/api/system.string){target="_blank"}
    String[]{#LST6F552B99_5}
    \
    Unit in which magnitude is expressed.

#### Implements {#implements .subHeading}

[ICoordSystem[]{#LST6F552B99_6}](M_Intergraph_CoordSystems_ICoordSystem_GetVertResByPaperHeightVal.htm)

GetVertResByPaperHeightVal(Double[]{#LST6F552B99_7}

, String[]{#LST6F552B99_8}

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
such as the expression \"a thousandth of an inch resolution for the
storage of my paper heights\", where 0.001 would be the magnitude and
\"in\" would be the unit.

For coordinate systems with projected or geographic base storage types,
the vertical resolution directly affects the scaling of the Z-storage
dimension. For a coordinate system with a geocentric base storage type,
the vertical resolution does not directly affect the scaling of the
Z-storage dimension. Instead, it is an indicator of the accuracy and
resolution of the heights generated from geocentric (X, Y, and Z) data
locations.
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
[ICoordSystem[]{#LST6F552B99_9}](M_Intergraph_CoordSystems_ICoordSystem_GetHorizResByAngAlongGroundVal.htm)

GetHorizResByAngAlongGroundVal(Double[]{#LST6F552B99_10}

, String[]{#LST6F552B99_11}

)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LST6F552B99_12}](M_Intergraph_CoordSystems_ICoordSystem_GetHorizResByGroundDistVal.htm)

GetHorizResByGroundDistVal(Double[]{#LST6F552B99_13}

, String[]{#LST6F552B99_14}

)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LST6F552B99_15}](M_Intergraph_CoordSystems_ICoordSystem_GetHorizResByPaperDistVal.htm)

GetHorizResByPaperDistVal(Double[]{#LST6F552B99_16}

, String[]{#LST6F552B99_17}

)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LST6F552B99_18}](M_Intergraph_CoordSystems_ICoordSystem_GetVertResByHeightVal.htm)

GetVertResByHeightVal(Double[]{#LST6F552B99_19}

, String[]{#LST6F552B99_20}

)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LST6F552B99_21}](M_Intergraph_CoordSystems_ICoordSystem_SetHorizResByAngAlongGroundVal.htm)

SetHorizResByAngAlongGroundVal(Double, String)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LST6F552B99_22}](M_Intergraph_CoordSystems_ICoordSystem_SetHorizResByGroundDistVal.htm)

SetHorizResByGroundDistVal(Double, String)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LST6F552B99_23}](M_Intergraph_CoordSystems_ICoordSystem_SetHorizResByPaperDistVal.htm)

SetHorizResByPaperDistVal(Double, String)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LST6F552B99_24}](M_Intergraph_CoordSystems_ICoordSystem_SetVertResByHeightVal.htm)

SetVertResByHeightVal(Double, String)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LST6F552B99_25}](M_Intergraph_CoordSystems_ICoordSystem_SetVertResByPaperHeightVal.htm)

SetVertResByPaperHeightVal(Double, String)
:::
::::::::::::::
::::::::::::::::::::::::::::::::::
:::::::::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
