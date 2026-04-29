::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::::::::::::::::: pageBody
::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  IMonikerCRSIDTranslator[]{#LSTE5675615_0}
  MonikerFromCRSID Method

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Returns a moniker and type of CRS ID from given CRS ID value.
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
bool MonikerFromCRSID(
    string crsIdValue,
    out string crsMoniker,
    out string crsIdType
)
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Function MonikerFromCRSID ( 
    crsIdValue As String,
    <OutAttribute> ByRef crsMoniker As String,
    <OutAttribute> ByRef crsIdType As String
) As Boolean
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
bool MonikerFromCRSID(
    String^ crsIdValue, 
    [OutAttribute] String^% crsMoniker, 
    [OutAttribute] String^% crsIdType
)
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
abstract MonikerFromCRSID : 
        crsIdValue : string * 
        crsMoniker : string byref * 
        crsIdType : string byref -> bool 
```
:::
:::::::::
:::::::::::::::

#### Parameters {#parameters .subHeading}

[crsIdValue]{.parameter}
:   Type: [System[]{#LSTE5675615_1}](https://docs.microsoft.com/dotnet/api/system.string){target="_blank"}
    String\
    The string containing CRS ID value.

[crsMoniker]{.parameter}
:   Type: [System[]{#LSTE5675615_2}](https://docs.microsoft.com/dotnet/api/system.string){target="_blank"}
    String[]{#LSTE5675615_3}
    \
    The CRS moniker to be converted to CRS ID based on specified CRS ID
    type.

[crsIdType]{.parameter}
:   Type: [System[]{#LSTE5675615_4}](https://docs.microsoft.com/dotnet/api/system.string){target="_blank"}
    String[]{#LSTE5675615_5}
    \
    The CRS ID type.

#### Return Value {#return-value .subHeading}

Type: [Boolean](https://docs.microsoft.com/dotnet/api/system.boolean){target="_blank"}\
Returns **true** if the conversion succeeded, otherwise **false**.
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
[IMonikerCRSIDTranslator
Interface](T_Intergraph_CoordSystems_IMonikerCRSIDTranslator.htm)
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
