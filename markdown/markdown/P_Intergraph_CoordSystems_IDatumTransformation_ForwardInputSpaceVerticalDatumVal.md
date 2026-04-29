::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::::::::::::::::::::: pageBody
::::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  IDatumTransformation[]{#LST423F293A_0}
  ForwardInputSpaceVerticalDatumVal Property

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Sets or returns the forward input space vertical datum using a
predefined vertical datum constant. When transforming in the forward
direction, this is the source vertical datum.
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
CSVerticalDatumConstants ForwardInputSpaceVerticalDatumVal { get; set; }
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Property ForwardInputSpaceVerticalDatumVal As CSVerticalDatumConstants
    Get
    Set
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
property CSVerticalDatumConstants ForwardInputSpaceVerticalDatumVal {
    CSVerticalDatumConstants get ();
    void set (CSVerticalDatumConstants value);
}
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
abstract ForwardInputSpaceVerticalDatumVal : CSVerticalDatumConstants with get, set
```
:::
:::::::::
:::::::::::::::

#### Property Value {#property-value .subHeading}

Type: [CSVerticalDatumConstants](T_Intergraph_CoordSystems_CSVerticalDatumConstants.htm)
::::::::::::::::

::: {#seeAlsoSection .collapsibleAreaRegion}
[![](../icons/SectionExpanded.png){#ID2RBToggle .collapseToggle}See
Also]{.collapsibleRegionTitle onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::::::::: {#ID2RBSection .collapsibleSection}
#### Reference {#reference .subHeading}

::: seeAlsoStyle
[IDatumTransformation
Interface](T_Intergraph_CoordSystems_IDatumTransformation.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::

::: seeAlsoStyle
[IDatumTransformation[]{#LST423F293A_1}](P_Intergraph_CoordSystems_IDatumTransformation_Direction.htm)

Direction
:::

::: seeAlsoStyle
[IDatumTransformation[]{#LST423F293A_2}](P_Intergraph_CoordSystems_IDatumTransformation_ForwardInputSpaceVerticalDatumStr.htm)

ForwardInputSpaceVerticalDatumStr
:::

::: seeAlsoStyle
[IDatumTransformation[]{#LST423F293A_3}](P_Intergraph_CoordSystems_IDatumTransformation_ForwardOutputSpaceVerticalDatumStr.htm)

ForwardOutputSpaceVerticalDatumStr
:::

::: seeAlsoStyle
[IDatumTransformation[]{#LST423F293A_4}](P_Intergraph_CoordSystems_IDatumTransformation_ForwardOutputSpaceVerticalDatumVal.htm)

ForwardOutputSpaceVerticalDatumVal
:::
:::::::::
:::::::::::::::::::::::::::
::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
