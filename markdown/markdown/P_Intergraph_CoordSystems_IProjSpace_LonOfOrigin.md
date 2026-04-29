::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  IProjSpace[]{#LST26C8ED25_0}
  LonOfOrigin Property

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Sets or returns the longitude of origin projection parameter using a
double precision value. This property is always in radians with positive
values increasing towards east.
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
double LonOfOrigin { get; set; }
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Property LonOfOrigin As Double
    Get
    Set
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
property double LonOfOrigin {
    double get ();
    void set (double value);
}
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
abstract LonOfOrigin : float with get, set
```
:::
:::::::::
:::::::::::::::

#### Property Value {#property-value .subHeading}

Type: [Double](https://docs.microsoft.com/dotnet/api/system.double){target="_blank"}
::::::::::::::::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::::: {#ID2RBSection .collapsibleSection}
For most projection algorithms this parameter is the longitude of the
geographic origin of the projection. These are the exceptions:

For the Laborde, Oblique Mercator, Rectified Skew Orthomorphic, preset
Hungarian (EOV and Oblique Cylindric), and preset Switzerland LV
projections this parameter refers to the longitude of the map center.
For each of the two State Plane Coordinate System projections in the
single case of the Alaska 1 zone this parameter refers to the longitude
of the map center.

Valid values accepted by the **LonOfOrigin** property are always in
radians and must fall within the range of -2pi to 2pi radians. Values
outside of this range produce an error. In this case, the property
retains its last valid value. The **LonOfOrigin** property normalizes
values set between pi and 2pi and betweeen -pi and -2pi to fall within
the -pi to pi radian interval and stores the normalized value.

The
[ProjAlgorithmValue](P_Intergraph_CoordSystems_IProjSpace_ProjAlgorithmValue.htm)
or
[ProjAlgorithmString](P_Intergraph_CoordSystems_IProjSpace_ProjAlgorithmString.htm)
property automatically sets the **LonOfOrigin** property to a predefined
default value. Therefore, resetting either of these projection algorithm
properties after changing the **LonOfOrigin** property value resets the
**LonOfOrigin** property to its predefined value.

For the Oblique Mercator projection algorithm, the **LonOfOrigin**
property is read-write when the
[AzimuthDefinitionMode](P_Intergraph_CoordSystems_IProjSpace_AzimuthDefinitionMode.htm)
is [csadmDirect]{.code} and read-only when the azimuth definition mode
is [csadmByTwoPoints]{.code}.

The following projections preset the **LonOfOrigin** property and do not
allow it to be modified directly. For all of these cases the property is
read-only.

::: tableSection
  --------------------------------------
  Bipolar Oblique Conic Conformal
  British National Grid
  Budapest Stereographic
  EOV
  Hungarian Oblique Cylindric
  Krovak
  MK_TM
  New Brunswick Stereographic
  New Zealand Map Grid
  New Zealand Transverse Mercator
  RD (Amersfoort)
  SI_TM
  Spherical Mercator for Visualization
  Switzerland LV
  --------------------------------------
:::

These zoned projections also preset the **LonOfOrigin** property. For
all of these cases the property is read-only.

::: tableSection
  --------------------------------
  ARC
  Gauss-Boaga
  Gauss Conformal
  Gauss-Kruger
  HR_HDKS
  Japan Plane Rectangular
  KKJ
  RT 90
  State Plane Coordinate Systems
  SWEREF 99
  Universal Polar Stereographic
  Universal Transverse Mercator
  --------------------------------
:::
:::::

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
[IProjSpace[]{#LST26C8ED25_1}](P_Intergraph_CoordSystems_IProjSpace_LatOfOrigin.htm)

LatOfOrigin
:::
::::::
::::::::::::::::::::::::::::
:::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
