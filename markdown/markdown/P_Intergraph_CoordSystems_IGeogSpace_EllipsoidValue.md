::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  IGeogSpace[]{#LSTB9830F4A_0}
  EllipsoidValue Property

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Sets or returns the reference ellipsoid using a predefined ellipsoid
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
CSEllipsoidConstants EllipsoidValue { get; set; }
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Property EllipsoidValue As CSEllipsoidConstants
    Get
    Set
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
property CSEllipsoidConstants EllipsoidValue {
    CSEllipsoidConstants get ();
    void set (CSEllipsoidConstants value);
}
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
abstract EllipsoidValue : CSEllipsoidConstants with get, set
```
:::
:::::::::
:::::::::::::::

#### Property Value {#property-value .subHeading}

Type: [CSEllipsoidConstants](T_Intergraph_CoordSystems_CSEllipsoidConstants.htm)
::::::::::::::::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
The reference ellipsoid is used by many projection algorithms for
transforming points between the geographic and projected reference
spaces.

The **EllipsoidValue** property can be set only if the geodetic datum is
set to user-defined. If the geodetic datum is set to any other value,
the ellipsoid is preset and cannot be changed without first changing the
geodetic datum. The geodetic datum can be set to user-defined by setting
the
[GeodeticDatumValue](P_Intergraph_CoordSystems_IGeogSpace_GeodeticDatumValue.htm)
property to [csgdUserDefined]{.code} or the
[GeodeticDatumString](P_Intergraph_CoordSystems_IGeogSpace_GeodeticDatumString.htm)
property to \"user-defined (non-standard)\".

Setting the reference ellipsoid to any value other than user-defined
automatically sets the equatorial radius, polar radius, eccentricity,
flattening, and flattening inverse ellipsoid parameters.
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
[IGeogSpace Interface](T_Intergraph_CoordSystems_IGeogSpace.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::

::: seeAlsoStyle
[IGeogSpace[]{#LSTB9830F4A_1}](P_Intergraph_CoordSystems_IGeogSpace_EllipsoidString.htm)

EllipsoidString
:::

::: seeAlsoStyle
[IGeogSpace[]{#LSTB9830F4A_2}](P_Intergraph_CoordSystems_IGeogSpace_GeodeticDatumString.htm)

GeodeticDatumString
:::

::: seeAlsoStyle
[IGeogSpace[]{#LSTB9830F4A_3}](P_Intergraph_CoordSystems_IGeogSpace_GeodeticDatumValue.htm)

GeodeticDatumValue
:::
::::::::
::::::::::::::::::::::::::::
:::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
