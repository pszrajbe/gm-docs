::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::::::::::::::::::::: pageBody
::::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  IMultipleRegression[]{#LSTB3C3ABB0_0}
  ModelTypeValue Property

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Sets or returns the multiple regression model using a predefined model
constant.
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
CSMultipleRegressionModelConstants ModelTypeValue { get; set; }
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Property ModelTypeValue As CSMultipleRegressionModelConstants
    Get
    Set
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
property CSMultipleRegressionModelConstants ModelTypeValue {
    CSMultipleRegressionModelConstants get ();
    void set (CSMultipleRegressionModelConstants value);
}
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
abstract ModelTypeValue : CSMultipleRegressionModelConstants with get, set
```
:::
:::::::::
:::::::::::::::

#### Property Value {#property-value .subHeading}

Type: [CSMultipleRegressionModelConstants](T_Intergraph_CoordSystems_CSMultipleRegressionModelConstants.htm)
::::::::::::::::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
The multiple regression model defines a set of predefined coefficients
in a polynomial transformation between geodetic coordinates on a given
local datum and geodetic coordinates on the WGS84 datum.

These models originated with the U.S. National Geospatial-Intelligence
Agency (NGA). Although all of the models originally defined by the NGA
are available here in order to support old data which uses them, users
should know that in the current revision of NGA Technical Report 8350.2
the NGA encourages the use of only certain models that are intended for
\"continental size\" datums. These approved models are:

- [csmrmNorthAmericanDatum1927lower48]{.code}
- [csmrmNorthAmericanDatum1927Canada]{.code}
- [csmrmSouthAmericanDatum1969]{.code}
- [csmrmAustralianGeodeticDatum1966]{.code}
- [csmrmAustralianGeodeticDatum1984]{.code}
- [csmrmEuropeanDatum1950Western]{.code}
- [csmrmCampoInchauspeDatumArgentina]{.code}
- [csmrmCorregoAlegreDatumBrazil]{.code}
:::

::: {#seeAlsoSection .collapsibleAreaRegion}
[![](../icons/SectionExpanded.png){#ID3RBToggle .collapseToggle}See
Also]{.collapsibleRegionTitle onclick="SectionExpandCollapse('ID3RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID3RB', event)"
tabindex="0"}
:::

::::::: {#ID3RBSection .collapsibleSection}
#### Reference {#reference .subHeading}

::: seeAlsoStyle
[IMultipleRegression
Interface](T_Intergraph_CoordSystems_IMultipleRegression.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::

::: seeAlsoStyle
[IMultipleRegression[]{#LSTB3C3ABB0_1}](P_Intergraph_CoordSystems_IMultipleRegression_ModelTypeString.htm)

ModelTypeString
:::

::: seeAlsoStyle
[IMultipleRegression[]{#LSTB3C3ABB0_2}](P_Intergraph_CoordSystems_IMultipleRegression_MultRegressionModelTypeStrings.htm)

MultRegressionModelTypeStrings
:::
:::::::
:::::::::::::::::::::::::::
::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
