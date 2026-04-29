::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::::::::::::::::::: pageBody
::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  CoordSystem[]{#LST11607C53_0}
  GetEPSGCRSCode Method (CSEPSGCRSTypeConstants[]{#LST11607C53_1}
  , Boolean[]{#LST11607C53_2}
  )

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Returns the defining EPSG Coordinate Reference System code for the
current [CoordSystem](T_Intergraph_CoordSystems_CoordSystem.htm) Object,
along with the CRS type of that code. Also returns an indication of
whether the method needed to recalculate the CRS code because some
defining property had changed after the code was previously defined.
That previous definition could be either the result of a call to the
[FromEPSGCRSCode(Int32)](M_Intergraph_CoordSystems_CoordSystem_FromEPSGCRSCode.htm)
method or the result of a previous recalculation by this method.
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
public int GetEPSGCRSCode(
    out CSEPSGCRSTypeConstants codeType,
    out bool requiredRecalculation
)
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Public Function GetEPSGCRSCode ( 
    <OutAttribute> ByRef codeType As CSEPSGCRSTypeConstants,
    <OutAttribute> ByRef requiredRecalculation As Boolean
) As Integer
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
public:
int GetEPSGCRSCode(
    [OutAttribute] CSEPSGCRSTypeConstants% codeType, 
    [OutAttribute] bool% requiredRecalculation
)
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
member GetEPSGCRSCode : 
        codeType : CSEPSGCRSTypeConstants byref * 
        requiredRecalculation : bool byref -> int 
```
:::
:::::::::
:::::::::::::::

#### Parameters {#parameters .subHeading}

[codeType]{.parameter}
:   Type: [Intergraph.CoordSystems[]{#LST11607C53_3}](T_Intergraph_CoordSystems_CSEPSGCRSTypeConstants.htm)
    CSEPSGCRSTypeConstants[]{#LST11607C53_4}
    \
    The Coordinate Reference System type of the returned CRS code. If
    the Object\'s definition does not match a supported CRS code,
    [Unknown](T_Intergraph_CoordSystems_CSEPSGCRSTypeConstants.htm) will
    be returned.

[requiredRecalculation]{.parameter}
:   Type: [System[]{#LST11607C53_5}](https://docs.microsoft.com/dotnet/api/system.boolean){target="_blank"}
    Boolean[]{#LST11607C53_6}
    \
    [true]{.code} or [false]{.code} value indicating whether the
    [CoordSystem](T_Intergraph_CoordSystems_CoordSystem.htm) needed to
    recalculate the CRS code because some defining property had changed
    after the code was previously defined.

#### Return Value {#return-value .subHeading}

Type: [Int32](https://docs.microsoft.com/dotnet/api/system.int32){target="_blank"}\
A valid EPSG Coordinate Reference System code supported by the
Intergraph.CoordSystems assembly. This CRS code encapsulates the current
[CoordSystem](T_Intergraph_CoordSystems_CoordSystem.htm) Object\'s
definition. If the Object\'s definition does not match a supported CRS
code, 0 will be returned.
::::::::::::::::

::: {#seeAlsoSection .collapsibleAreaRegion}
[![](../icons/SectionExpanded.png){#ID2RBToggle .collapseToggle}See
Also]{.collapsibleRegionTitle onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::::::: {#ID2RBSection .collapsibleSection}
#### Reference {#reference .subHeading}

::: seeAlsoStyle
[CoordSystem Class](T_Intergraph_CoordSystems_CoordSystem.htm)
:::

::: seeAlsoStyle
[GetEPSGCRSCode
Overload](Overload_Intergraph_CoordSystems_CoordSystem_GetEPSGCRSCode.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::

::: seeAlsoStyle
[CoordSystem[]{#LST11607C53_7}](M_Intergraph_CoordSystems_CoordSystem_FromEPSGCRSCode.htm)

FromEPSGCRSCode(Int32)
:::
:::::::
:::::::::::::::::::::::::
::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
