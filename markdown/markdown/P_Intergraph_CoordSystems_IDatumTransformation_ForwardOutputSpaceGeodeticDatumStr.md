::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  IDatumTransformation[]{#LST7CA4A440_0}
  ForwardOutputSpaceGeodeticDatumStr Property

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Sets or returns the forward output space horizontal geodetic datum using
a character string from a list of standard (predefined) or named
(configurable) geodetic datum character string names. When transforming
in the forward direction this is the destination (target) geodetic
datum.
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
string ForwardOutputSpaceGeodeticDatumStr { get; set; }
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Property ForwardOutputSpaceGeodeticDatumStr As String
    Get
    Set
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
property String^ ForwardOutputSpaceGeodeticDatumStr {
    String^ get ();
    void set (String^ value);
}
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
abstract ForwardOutputSpaceGeodeticDatumStr : string with get, set
```
:::
:::::::::
:::::::::::::::

#### Property Value {#property-value .subHeading}

Type: [String](https://docs.microsoft.com/dotnet/api/system.string){target="_blank"}
::::::::::::::::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
When using the **ForwardOutputSpaceGeodeticDatumStr** property to set
the forward output space geodetic datum, the string assigned to this
property must be an alpha-numeric character string that matches one of
those within the
[GeodeticDatumStrings](P_Intergraph_CoordSystems_IDatumTransformation_GeodeticDatumStrings.htm)
collection.
:::

::: {#seeAlsoSection .collapsibleAreaRegion}
[![](../icons/SectionExpanded.png){#ID3RBToggle .collapseToggle}See
Also]{.collapsibleRegionTitle onclick="SectionExpandCollapse('ID3RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID3RB', event)"
tabindex="0"}
:::

:::::::::: {#ID3RBSection .collapsibleSection}
#### Reference {#reference .subHeading}

::: seeAlsoStyle
[IDatumTransformation
Interface](T_Intergraph_CoordSystems_IDatumTransformation.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::

::: seeAlsoStyle
[IDatumTransformation[]{#LST7CA4A440_1}](P_Intergraph_CoordSystems_IDatumTransformation_Direction.htm)

Direction
:::

::: seeAlsoStyle
[IDatumTransformation[]{#LST7CA4A440_2}](P_Intergraph_CoordSystems_IDatumTransformation_ForwardInputSpaceGeodeticDatumStr.htm)

ForwardInputSpaceGeodeticDatumStr
:::

::: seeAlsoStyle
[IDatumTransformation[]{#LST7CA4A440_3}](P_Intergraph_CoordSystems_IDatumTransformation_ForwardInputSpaceGeodeticDatumVal.htm)

ForwardInputSpaceGeodeticDatumVal
:::

::: seeAlsoStyle
[IDatumTransformation[]{#LST7CA4A440_4}](P_Intergraph_CoordSystems_IDatumTransformation_ForwardOutputSpaceGeodeticDatumVal.htm)

ForwardOutputSpaceGeodeticDatumVal
:::

::: seeAlsoStyle
[IDatumTransformation[]{#LST7CA4A440_5}](P_Intergraph_CoordSystems_IDatumTransformation_GeodeticDatumStrings.htm)

GeodeticDatumStrings
:::
::::::::::
::::::::::::::::::::::::::::::
:::::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
