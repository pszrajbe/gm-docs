::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::::::::::::::::::::: pageBody
::::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  IProjSpace[]{#LSTE014EDC3_0}
  ZoneValue Property

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Sets or returns the zone projection parameter using a unitless integer
value.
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
int ZoneValue { get; set; }
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Property ZoneValue As Integer
    Get
    Set
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
property int ZoneValue {
    int get ();
    void set (int value);
}
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
abstract ZoneValue : int with get, set
```
:::
:::::::::
:::::::::::::::

#### Property Value {#property-value .subHeading}

Type: [Int32](https://docs.microsoft.com/dotnet/api/system.int32){target="_blank"}
::::::::::::::::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

:::: {#ID2RBSection .collapsibleSection}
The **ZoneValue** property can be set or referenced only if the zone
parameter is a valid parameter of the currently assigned projection
algorithm. Referencing or attempting to set this property for
non-applicable projection algorithms results in an error. The zone
parameter is applicable when the projection algorithm is defined as one
of the following:

::: tableSection
  ------------------------------------
  ARC
  Gauss-Boaga
  Gauss Conformal
  Gauss-Kruger (3-degree)
  Gauss-Kruger (6-degree)
  HR_HDKS
  Japan Plane Rectangular (JGD2000)
  Japan Plane Rectangular (Tokyo)
  KKJ
  RT 90
  State Plane Coordinate System 1927
  State Plane Coordinate System 1983
  SWEREF 99
  Universal Transverse Mercator
  UTM with Easting Zone Prefix
  ------------------------------------
:::

The valid range of zone numbers for ARC is 1 - 18 (zones 10-18 are
referenced using the letters A - H plus J in some standards).

The valid range of zone numbers for Gauss-Boaga is 1 - 2.

The valid range of zone numbers for Gauss Conformal is 1 - 9.

The valid range of zone numbers for Gauss-Kruger (3-degree) is 0 - 64.

The valid range of zone numbers for Gauss-Kruger (6-degree) is 0 - 60.

The valid zone numbers for HR_HDKS are: 165, 50, 60.

The valid range of zone numbers for Japan Plane Rectangular is 1 - 19.

The valid range of zone numbers for KKJ is 0 - 5.

The valid zone numbers for RT 90 are: -75, -50, -25, 0, 25, 50.

The valid values for the State Plane Coordinate Systems are well-known
and published by the U.S. National Geodetic Survey.

The valid zone numbers for SWEREF 99 are: 0, 1200, 1330, 1415, 1500,
1545, 1630, 1715, 1800, 1845, 2015, 2145, 2315.

The valid range for Universal Transverse Mercator is 1 - 60.

Changing the **ZoneValue** property value automatically changes the
[ZoneString](P_Intergraph_CoordSystems_IProjSpace_ZoneString.htm)
property value. Depending on the currently assigned projection
algorithm, changing the **ZoneValue** property value may change
additional property values.

For HR_HDKS the desired display value is multiplied by 10 to produce the
integer zone number.

For RT 90 the number of gon (grad) west (using negative sign) or east of
Stockholm for the zone\'s central meridian is multiplied by 10 to
produce the integer zone number.

For SWEREF 99 the value 0 indicates the special zone for the entire
nation and the zone number for all other zones is calculated from the
deg:min value for each zone\'s central meridian, as ((dd \* 100) + mm).

The
[ProjAlgorithmValue](P_Intergraph_CoordSystems_IProjSpace_ProjAlgorithmValue.htm)
or
[ProjAlgorithmString](P_Intergraph_CoordSystems_IProjSpace_ProjAlgorithmString.htm)
property automatically sets the **ZoneValue** property to a predefined
default value when the algorithm is set to a value for which the zone is
a valid parameter. Therefore, resetting either of these projection
algorithm properties after changing the **ZoneValue** property value
resets the **ZoneValue** property to its predefined value.

Setting the projection algorithm to Gauss-Kruger (3-degree) or SWEREF 99
sets the zone number to 0. Setting the projection algorithm to Universal
Transverse Mercator sets the zone number to 15. Setting the projection
algorithm to UTM with Easting Zone Prefix sets the zone number to 32.
Setting the projection algorithm to either State Plane system sets the
zone number to 101. Setting the projection algorithm to ARC,
Gauss-Boaga, Gauss Conformal, Gauss-Kruger (6-degree), or Japan Plane
Rectangular sets the zone number to 1. Setting the projection algorithm
to KKJ sets the zone number to 3. Setting the projection algorithm to
HR_HDKS sets the zone number to 165. Setting the projection algorithm to
RT 90 sets the zone number to -25.
::::

::: {#seeAlsoSection .collapsibleAreaRegion}
[![](../icons/SectionExpanded.png){#ID3RBToggle .collapseToggle}See
Also]{.collapsibleRegionTitle onclick="SectionExpandCollapse('ID3RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID3RB', event)"
tabindex="0"}
:::

:::::: {#ID3RBSection .collapsibleSection}
#### Reference {#reference .subHeading}

::: seeAlsoStyle
[IProjSpace Interface](T_Intergraph_CoordSystems_IProjSpace.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::

::: seeAlsoStyle
[IProjSpace[]{#LSTE014EDC3_1}](P_Intergraph_CoordSystems_IProjSpace_ZoneString.htm)

ZoneString
:::
::::::
:::::::::::::::::::::::::::
::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
