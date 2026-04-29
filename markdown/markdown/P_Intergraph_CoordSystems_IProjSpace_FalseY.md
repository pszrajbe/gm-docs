::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  IProjSpace[]{#LST59362304_0}
  FalseY Property

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Sets or returns the false Y projection parameter using a double
precision value in meters.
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
double FalseY { get; set; }
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Property FalseY As Double
    Get
    Set
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
property double FalseY {
    double get ();
    void set (double value);
}
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
abstract FalseY : float with get, set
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
The false Y projection parameter specifies the Y coordinate value that
is assigned to the origin of the projection, with the following
exceptions:

- For the Laborde, preset Hungarian (EOV and Oblique Cylindric), and
  preset Switzerland LV projection algorithms, the false Y value applies
  to the map center.
- For the Oblique Mercator and Rectified Skew Orthomorphic projection
  algorithms, the false Y value applies to the skew origin.
- For each of the two State Plane Coordinate System projections in the
  single case of the Alaska 1 zone, the false Y value applies to the
  skew origin.

The
[ProjAlgorithmValue](P_Intergraph_CoordSystems_IProjSpace_ProjAlgorithmValue.htm)
or
[ProjAlgorithmString](P_Intergraph_CoordSystems_IProjSpace_ProjAlgorithmString.htm)
property automatically sets the **FalseY** property to a predefined
default value. Therefore, resetting either of these projection algorithm
properties after changing the **FalseY** property value resets the
**FalseY**property to its predefined value.

These zoned projections set the **FalseY** property to a value specific
to the chosen zone:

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

The following projections also preset the **FalseY** property:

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

For these zoned and preset projections, the **FalseY** property is
read-only.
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
[IProjSpace[]{#LST59362304_1}](P_Intergraph_CoordSystems_IProjSpace_FalseX.htm)

FalseX
:::
::::::
::::::::::::::::::::::::::::
:::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
