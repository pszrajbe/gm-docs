::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::::::::::::::::: pageBody
::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  IRefSpaceMgr[]{#LSTF8015317_0}
  GetScaleFactors Method

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Returns the scale factors of the projection reference space at a
specified geographic point. These scale factors reflect the distortion
along the projected parallel (k), along the projected meridian (h), and
in the projected area (s).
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
void GetScaleFactors(
    double longitude,
    double latitude,
    double height,
    out double k,
    out double h,
    out double s
)
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Sub GetScaleFactors ( 
    longitude As Double,
    latitude As Double,
    height As Double,
    <OutAttribute> ByRef k As Double,
    <OutAttribute> ByRef h As Double,
    <OutAttribute> ByRef s As Double
)
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
void GetScaleFactors(
    double longitude, 
    double latitude, 
    double height, 
    [OutAttribute] double% k, 
    [OutAttribute] double% h, 
    [OutAttribute] double% s
)
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
abstract GetScaleFactors : 
        longitude : float * 
        latitude : float * 
        height : float * 
        k : float byref * 
        h : float byref * 
        s : float byref -> unit 
```
:::
:::::::::
:::::::::::::::

#### Parameters {#parameters .subHeading}

[longitude]{.parameter}
:   Type: [System[]{#LSTF8015317_1}](https://docs.microsoft.com/dotnet/api/system.double){target="_blank"}
    Double\
    The longitude of the specified point (in radians).

[latitude]{.parameter}
:   Type: [System[]{#LSTF8015317_2}](https://docs.microsoft.com/dotnet/api/system.double){target="_blank"}
    Double\
    The latitude of the specified point (in radians).

[height]{.parameter}
:   Type: [System[]{#LSTF8015317_3}](https://docs.microsoft.com/dotnet/api/system.double){target="_blank"}
    Double\
    The height of the specified point (in meters). In an application
    limited to 2-D this value may be set to zero.

[k]{.parameter}
:   Type: [System[]{#LSTF8015317_4}](https://docs.microsoft.com/dotnet/api/system.double){target="_blank"}
    Double[]{#LSTF8015317_5}
    \
    The unitless scale factor that reflects the distortion along the
    projected parallel.

[h]{.parameter}
:   Type: [System[]{#LSTF8015317_6}](https://docs.microsoft.com/dotnet/api/system.double){target="_blank"}
    Double[]{#LSTF8015317_7}
    \
    The unitless scale factor that reflects the distortion along the
    projected meridian.

[s]{.parameter}
:   Type: [System[]{#LSTF8015317_8}](https://docs.microsoft.com/dotnet/api/system.double){target="_blank"}
    Double[]{#LSTF8015317_9}
    \
    The unitless scale factor that reflects the distortion in the
    projected area.
::::::::::::::::

::: {#seeAlsoSection .collapsibleAreaRegion}
[![](../icons/SectionExpanded.png){#ID2RBToggle .collapseToggle}See
Also]{.collapsibleRegionTitle onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::::: {#ID2RBSection .collapsibleSection}
#### Reference {#reference .subHeading}

::: seeAlsoStyle
[IRefSpaceMgr Interface](T_Intergraph_CoordSystems_IRefSpaceMgr.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::
:::::
:::::::::::::::::::::::
::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
