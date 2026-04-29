::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  CoordSystem[]{#LSTC8E92EDF_0}
  ICoordSystem[]{#LSTC8E92EDF_1}
  GetStorageMeridianConvergence Method

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Returns the meridian convergence of the storage reference space at a
specified geographic point. This meridian convergence is the angle from
the positive Y storage space axis to geographic North.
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
double ICoordSystem.GetStorageMeridianConvergence(
    double longitude,
    double latitude,
    double height
)
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Private Function GetStorageMeridianConvergence ( 
    longitude As Double,
    latitude As Double,
    height As Double
) As Double Implements ICoordSystem.GetStorageMeridianConvergence
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private:
virtual double GetStorageMeridianConvergence(
    double longitude, 
    double latitude, 
    double height
) sealed = ICoordSystem::GetStorageMeridianConvergence
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private abstract GetStorageMeridianConvergence : 
        longitude : float * 
        latitude : float * 
        height : float -> float 
private override GetStorageMeridianConvergence : 
        longitude : float * 
        latitude : float * 
        height : float -> float 
```
:::
:::::::::
:::::::::::::::

#### Parameters {#parameters .subHeading}

[longitude]{.parameter}
:   Type: [System[]{#LSTC8E92EDF_2}](https://docs.microsoft.com/dotnet/api/system.double){target="_blank"}
    Double\
    The longitude of the specified point (in radians).

[latitude]{.parameter}
:   Type: [System[]{#LSTC8E92EDF_3}](https://docs.microsoft.com/dotnet/api/system.double){target="_blank"}
    Double\
    The latitude of the specified point (in radians).

[height]{.parameter}
:   Type: [System[]{#LSTC8E92EDF_4}](https://docs.microsoft.com/dotnet/api/system.double){target="_blank"}
    Double\
    The height of the specified point (in meters). In an application
    limited to 2-D this value may be set to zero.

#### Return Value {#return-value .subHeading}

Type: [Double](https://docs.microsoft.com/dotnet/api/system.double){target="_blank"}\
The storage meridian convergence angle (in radians).

#### Implements {#implements .subHeading}

[ICoordSystem[]{#LSTC8E92EDF_5}](M_Intergraph_CoordSystems_ICoordSystem_GetStorageMeridianConvergence.htm)

GetStorageMeridianConvergence(Double, Double, Double)\
::::::::::::::::

::: {#seeAlsoSection .collapsibleAreaRegion}
[![](../icons/SectionExpanded.png){#ID2RBToggle .collapseToggle}See
Also]{.collapsibleRegionTitle onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

:::::: {#ID2RBSection .collapsibleSection}
#### Reference {#reference .subHeading}

::: seeAlsoStyle
[CoordSystem Class](T_Intergraph_CoordSystems_CoordSystem.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::

::: seeAlsoStyle
[IRefSpaceMgr[]{#LSTC8E92EDF_6}](M_Intergraph_CoordSystems_IRefSpaceMgr_GetMeridianConvergence.htm)

GetMeridianConvergence(Double, Double, Double)
:::
::::::
::::::::::::::::::::::::
:::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
