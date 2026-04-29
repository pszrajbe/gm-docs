::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  ICoordSystem[]{#LST7DBAEE07_0}
  GetVertResByHeightVal Method

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Returns the vertical storage resolution in reference to a height above
the surface of the Earth.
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
void GetVertResByHeightVal(
    out double magnitude,
    out string unitString
)
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Sub GetVertResByHeightVal ( 
    <OutAttribute> ByRef magnitude As Double,
    <OutAttribute> ByRef unitString As String
)
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
void GetVertResByHeightVal(
    [OutAttribute] double% magnitude, 
    [OutAttribute] String^% unitString
)
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
abstract GetVertResByHeightVal : 
        magnitude : float byref * 
        unitString : string byref -> unit 
```
:::
:::::::::
:::::::::::::::

#### Parameters {#parameters .subHeading}

[magnitude]{.parameter}
:   Type: [System[]{#LST7DBAEE07_1}](https://docs.microsoft.com/dotnet/api/system.double){target="_blank"}
    Double[]{#LST7DBAEE07_2}
    \
    Magnitude of the vertical storage resolution.

[unitString]{.parameter}
:   Type: [System[]{#LST7DBAEE07_3}](https://docs.microsoft.com/dotnet/api/system.string){target="_blank"}
    String[]{#LST7DBAEE07_4}
    \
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
The resolution is returned as two components: magnitude and unit. This
form mimics the natural language describing data resolution (accuracy),
such as the expression \"a tenth of a meter resolution for the storage
of my heights\", where 0.1 would be the magnitude and \"m\" would be the
unit.

For coordinate systems with projected or geographic base storage types,
the vertical storage resolution directly affects the scaling of the
Z-storage dimension. For a coordinate system with a geocentric base
storage type, the vertical storage resolution does not directly affect
the scaling of the Z-storage dimension. Instead, it is an indicator of
the accuracy and resolution of the heights generated from geocentric (X,
Y, and Z) data locations.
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
[ICoordSystem[]{#LST7DBAEE07_5}](M_Intergraph_CoordSystems_ICoordSystem_GetHorizResByAngAlongGroundVal.htm)

GetHorizResByAngAlongGroundVal(Double[]{#LST7DBAEE07_6}

, String[]{#LST7DBAEE07_7}

)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LST7DBAEE07_8}](M_Intergraph_CoordSystems_ICoordSystem_GetHorizResByGroundDistVal.htm)

GetHorizResByGroundDistVal(Double[]{#LST7DBAEE07_9}

, String[]{#LST7DBAEE07_10}

)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LST7DBAEE07_11}](M_Intergraph_CoordSystems_ICoordSystem_GetHorizResByPaperDistVal.htm)

GetHorizResByPaperDistVal(Double[]{#LST7DBAEE07_12}

, String[]{#LST7DBAEE07_13}

)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LST7DBAEE07_14}](M_Intergraph_CoordSystems_ICoordSystem_GetVertResByPaperHeightVal.htm)

GetVertResByPaperHeightVal(Double[]{#LST7DBAEE07_15}

, String[]{#LST7DBAEE07_16}

)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LST7DBAEE07_17}](M_Intergraph_CoordSystems_ICoordSystem_SetHorizResByAngAlongGroundVal.htm)

SetHorizResByAngAlongGroundVal(Double, String)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LST7DBAEE07_18}](M_Intergraph_CoordSystems_ICoordSystem_SetHorizResByGroundDistVal.htm)

SetHorizResByGroundDistVal(Double, String)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LST7DBAEE07_19}](M_Intergraph_CoordSystems_ICoordSystem_SetHorizResByPaperDistVal.htm)

SetHorizResByPaperDistVal(Double, String)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LST7DBAEE07_20}](M_Intergraph_CoordSystems_ICoordSystem_SetVertResByHeightVal.htm)

SetVertResByHeightVal(Double, String)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LST7DBAEE07_21}](M_Intergraph_CoordSystems_ICoordSystem_SetVertResByPaperHeightVal.htm)

SetVertResByPaperHeightVal(Double, String)
:::
::::::::::::::
::::::::::::::::::::::::::::::::::
:::::::::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
