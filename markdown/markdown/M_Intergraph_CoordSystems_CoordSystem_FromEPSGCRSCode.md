::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  CoordSystem[]{#LSTE711AF4E_0}
  FromEPSGCRSCode Method

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Creates, instantiates and returns a
[CoordSystem](T_Intergraph_CoordSystems_CoordSystem.htm) Object from the
EPSG CRS Code parameter.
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
public static CoordSystem FromEPSGCRSCode(
    int epsgCRSCode
)
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Public Shared Function FromEPSGCRSCode ( 
    epsgCRSCode As Integer
) As CoordSystem
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
public:
static CoordSystem^ FromEPSGCRSCode(
    int epsgCRSCode
)
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
static member FromEPSGCRSCode : 
        epsgCRSCode : int -> CoordSystem 
```
:::
:::::::::
:::::::::::::::

#### Parameters {#parameters .subHeading}

[epsgCRSCode]{.parameter}
:   Type: [System[]{#LSTE711AF4E_1}](https://docs.microsoft.com/dotnet/api/system.int32){target="_blank"}
    Int32\
    A valid EPSG Coordinate Reference System code supported by the
    Intergraph.CoordSystems assembly. This method expects the supplied
    EPSG code to be within the valid range according to section 5.9.1 of
    EPSG guidance note 7.1, i.e., 1024 thru 32767 and 60000000 thru
    69999999 inclusive.

#### Return Value {#return-value .subHeading}

Type: [CoordSystem](T_Intergraph_CoordSystems_CoordSystem.htm)\
If an invalid EPSG CRS code is presented to this interface or if the
EPSG CRS code is unsupported, an exception will be thrown. Otherwise, a
new [CoordSystem](T_Intergraph_CoordSystems_CoordSystem.htm) object is
returned.
::::::::::::::::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
EPSG CRS codes 60000000 thru 69999999 are deprecated and, although
valid, are currently not supported by this software.
:::

::: {#seeAlsoSection .collapsibleAreaRegion}
[![](../icons/SectionExpanded.png){#ID3RBToggle .collapseToggle}See
Also]{.collapsibleRegionTitle onclick="SectionExpandCollapse('ID3RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID3RB', event)"
tabindex="0"}
:::

:::::: {#ID3RBSection .collapsibleSection}
#### Reference {#reference .subHeading}

::: seeAlsoStyle
[CoordSystem Class](T_Intergraph_CoordSystems_CoordSystem.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::

::: seeAlsoStyle
[CoordSystem[]{#LSTE711AF4E_2}](M_Intergraph_CoordSystems_CoordSystem_GetEPSGCRSCode_1.htm)

GetEPSGCRSCode(CSEPSGCRSTypeConstants[]{#LSTE711AF4E_3}

, Boolean[]{#LSTE711AF4E_4}

)
:::
::::::
::::::::::::::::::::::::::
:::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
