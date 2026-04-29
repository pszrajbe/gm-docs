::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::::::::::::::::::::: pageBody
::::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  DatumTransformation[]{#LST69078DB2_0}
  IDatumTransformation[]{#LST69078DB2_1}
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
CSVerticalDatumConstants IDatumTransformation.ForwardInputSpaceVerticalDatumVal { get; set; }
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Private Property ForwardInputSpaceVerticalDatumVal As CSVerticalDatumConstants
    Implements IDatumTransformation.ForwardInputSpaceVerticalDatumVal
    Get
    Set
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private:
virtual property CSVerticalDatumConstants ForwardInputSpaceVerticalDatumVal {
    CSVerticalDatumConstants get () sealed = IDatumTransformation::ForwardInputSpaceVerticalDatumVal::get;
    void set (CSVerticalDatumConstants value) sealed = IDatumTransformation::ForwardInputSpaceVerticalDatumVal::set;
}
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private abstract ForwardInputSpaceVerticalDatumVal : CSVerticalDatumConstants with get, set
private override ForwardInputSpaceVerticalDatumVal : CSVerticalDatumConstants with get, set
```
:::
:::::::::
:::::::::::::::

#### Property Value {#property-value .subHeading}

Type: [CSVerticalDatumConstants](T_Intergraph_CoordSystems_CSVerticalDatumConstants.htm)

#### Implements {#implements .subHeading}

[IDatumTransformation[]{#LST69078DB2_2}](P_Intergraph_CoordSystems_IDatumTransformation_ForwardInputSpaceVerticalDatumVal.htm)

ForwardInputSpaceVerticalDatumVal\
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
[DatumTransformation
Class](T_Intergraph_CoordSystems_DatumTransformation.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::

::: seeAlsoStyle
[IDatumTransformation[]{#LST69078DB2_3}](P_Intergraph_CoordSystems_IDatumTransformation_Direction.htm)

Direction
:::

::: seeAlsoStyle
[IDatumTransformation[]{#LST69078DB2_4}](P_Intergraph_CoordSystems_IDatumTransformation_ForwardInputSpaceVerticalDatumStr.htm)

ForwardInputSpaceVerticalDatumStr
:::

::: seeAlsoStyle
[IDatumTransformation[]{#LST69078DB2_5}](P_Intergraph_CoordSystems_IDatumTransformation_ForwardOutputSpaceVerticalDatumStr.htm)

ForwardOutputSpaceVerticalDatumStr
:::

::: seeAlsoStyle
[IDatumTransformation[]{#LST69078DB2_6}](P_Intergraph_CoordSystems_IDatumTransformation_ForwardOutputSpaceVerticalDatumVal.htm)

ForwardOutputSpaceVerticalDatumVal
:::
:::::::::
:::::::::::::::::::::::::::
::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
