::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::::::::::::::::::::::: pageBody
::::::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  DatumTransformation[]{#LST53A9DD06_0}
  IDatumTransformation[]{#LST53A9DD06_1}
  ForwardOutputSpaceGeodeticDatumVal Property

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Sets or returns the forward output space horizontal geodetic datum using
a predefined horizontal geodetic datum constant. When transforming in
the forward direction this is the destination (target) geodetic datum.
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
CSGeodeticDatumConstants IDatumTransformation.ForwardOutputSpaceGeodeticDatumVal { get; set; }
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Private Property ForwardOutputSpaceGeodeticDatumVal As CSGeodeticDatumConstants
    Implements IDatumTransformation.ForwardOutputSpaceGeodeticDatumVal
    Get
    Set
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private:
virtual property CSGeodeticDatumConstants ForwardOutputSpaceGeodeticDatumVal {
    CSGeodeticDatumConstants get () sealed = IDatumTransformation::ForwardOutputSpaceGeodeticDatumVal::get;
    void set (CSGeodeticDatumConstants value) sealed = IDatumTransformation::ForwardOutputSpaceGeodeticDatumVal::set;
}
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private abstract ForwardOutputSpaceGeodeticDatumVal : CSGeodeticDatumConstants with get, set
private override ForwardOutputSpaceGeodeticDatumVal : CSGeodeticDatumConstants with get, set
```
:::
:::::::::
:::::::::::::::

#### Property Value {#property-value .subHeading}

Type: [CSGeodeticDatumConstants](T_Intergraph_CoordSystems_CSGeodeticDatumConstants.htm)

#### Implements {#implements .subHeading}

[IDatumTransformation[]{#LST53A9DD06_2}](P_Intergraph_CoordSystems_IDatumTransformation_ForwardOutputSpaceGeodeticDatumVal.htm)

ForwardOutputSpaceGeodeticDatumVal\
::::::::::::::::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
This property cannot be used to specify a named datum from the
*NamedHDatum.ini* configuration file. The
[ForwardOutputSpaceGeodeticDatumStr](P_Intergraph_CoordSystems_IDatumTransformation_ForwardOutputSpaceGeodeticDatumStr.htm)
property must be used to specify a named datum. When the
[ForwardOutputSpaceGeodeticDatumStr](P_Intergraph_CoordSystems_IDatumTransformation_ForwardOutputSpaceGeodeticDatumStr.htm)
property is used to specify a named datum this property will return the
value [csgdNamed]{.code}, which by itself is an ambiguous definition of
the forward output space horizontal geodetic datum. When the value
[csgdNamed]{.code} is obtained, the caller must then reference the
[ForwardOutputSpaceGeodeticDatumStr](P_Intergraph_CoordSystems_IDatumTransformation_ForwardOutputSpaceGeodeticDatumStr.htm)
property to obtain a non-ambiguous definition of the forward output
space geodetic datum.
:::

::: {#seeAlsoSection .collapsibleAreaRegion}
[![](../icons/SectionExpanded.png){#ID3RBToggle .collapseToggle}See
Also]{.collapsibleRegionTitle onclick="SectionExpandCollapse('ID3RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID3RB', event)"
tabindex="0"}
:::

::::::::: {#ID3RBSection .collapsibleSection}
#### Reference {#reference .subHeading}

::: seeAlsoStyle
[DatumTransformation
Class](T_Intergraph_CoordSystems_DatumTransformation.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::

::: seeAlsoStyle
[IDatumTransformation[]{#LST53A9DD06_3}](P_Intergraph_CoordSystems_IDatumTransformation_Direction.htm)

Direction
:::

::: seeAlsoStyle
[IDatumTransformation[]{#LST53A9DD06_4}](P_Intergraph_CoordSystems_IDatumTransformation_ForwardInputSpaceGeodeticDatumStr.htm)

ForwardInputSpaceGeodeticDatumStr
:::

::: seeAlsoStyle
[IDatumTransformation[]{#LST53A9DD06_5}](P_Intergraph_CoordSystems_IDatumTransformation_ForwardInputSpaceGeodeticDatumVal.htm)

ForwardInputSpaceGeodeticDatumVal
:::

::: seeAlsoStyle
[IDatumTransformation[]{#LST53A9DD06_6}](P_Intergraph_CoordSystems_IDatumTransformation_ForwardOutputSpaceGeodeticDatumStr.htm)

ForwardOutputSpaceGeodeticDatumStr
:::
:::::::::
:::::::::::::::::::::::::::::
::::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
