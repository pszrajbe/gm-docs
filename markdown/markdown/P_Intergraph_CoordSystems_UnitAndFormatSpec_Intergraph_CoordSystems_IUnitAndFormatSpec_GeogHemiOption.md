::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  UnitAndFormatSpec[]{#LST343EBBE9_0}
  IUnitAndFormatSpec[]{#LST343EBBE9_1}
  GeogHemiOption Property

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Sets or returns the geographic hemisphere option used in formatting and
parsing geographic values and point strings.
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
CSGeographicHemisphereOptionConstants IUnitAndFormatSpec.GeogHemiOption { get; set; }
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Private Property GeogHemiOption As CSGeographicHemisphereOptionConstants
    Implements IUnitAndFormatSpec.GeogHemiOption
    Get
    Set
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private:
virtual property CSGeographicHemisphereOptionConstants GeogHemiOption {
    CSGeographicHemisphereOptionConstants get () sealed = IUnitAndFormatSpec::GeogHemiOption::get;
    void set (CSGeographicHemisphereOptionConstants value) sealed = IUnitAndFormatSpec::GeogHemiOption::set;
}
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private abstract GeogHemiOption : CSGeographicHemisphereOptionConstants with get, set
private override GeogHemiOption : CSGeographicHemisphereOptionConstants with get, set
```
:::
:::::::::
:::::::::::::::

#### Property Value {#property-value .subHeading}

Type: [CSGeographicHemisphereOptionConstants](T_Intergraph_CoordSystems_CSGeographicHemisphereOptionConstants.htm)

#### Implements {#implements .subHeading}

[IUnitAndFormatSpec[]{#LST343EBBE9_2}](P_Intergraph_CoordSystems_IUnitAndFormatSpec_GeogHemiOption.htm)

GeogHemiOption\
::::::::::::::::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
This property specifies the sign conventions for the axes of the
geographic system of longitudes and latitudes used in the area being
mapped. A typical setting is longitude positive east, latitude positive
north.

The constant values [csghoPrefixHemisphereDesignator]{.code} and
[csghoAppendHemisphereDesignator]{.code} specify that the hemisphere
will be designated by a prefix or suffix character instead of the
defaulting of the positive direction. Using
[csghoPrefixHemisphereDesignator]{.code} for example, \"W100, N40\"
indicates the location 100 degrees west of the prime meridian and 40
degrees north of the equator when the default geographic unit is degree.
:::

::: {#seeAlsoSection .collapsibleAreaRegion}
[![](../icons/SectionExpanded.png){#ID3RBToggle .collapseToggle}See
Also]{.collapsibleRegionTitle onclick="SectionExpandCollapse('ID3RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID3RB', event)"
tabindex="0"}
:::

:::::::: {#ID3RBSection .collapsibleSection}
#### Reference {#reference .subHeading}

::: seeAlsoStyle
[UnitAndFormatSpec
Class](T_Intergraph_CoordSystems_UnitAndFormatSpec.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::

::: seeAlsoStyle
[IUnitAndFormatSpec[]{#LST343EBBE9_3}](P_Intergraph_CoordSystems_IUnitAndFormatSpec_GeogCoordOrder.htm)

GeogCoordOrder
:::

::: seeAlsoStyle
[IUnitAndFormatSpec[]{#LST343EBBE9_4}](P_Intergraph_CoordSystems_IUnitAndFormatSpec_GeographicPrecision.htm)

GeographicPrecision
:::

::: seeAlsoStyle
[IUnitAndFormatSpec[]{#LST343EBBE9_5}](P_Intergraph_CoordSystems_IUnitAndFormatSpec_GeographicUnit.htm)

GeographicUnit
:::
::::::::
::::::::::::::::::::::::::::
:::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
