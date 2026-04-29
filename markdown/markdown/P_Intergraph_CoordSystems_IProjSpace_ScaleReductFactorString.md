::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  IProjSpace[]{#LST6615089_0}
  ScaleReductFactorString Property

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Sets or returns the scale reduction factor projection parameter using a
formatted numeric string. This property is a unitless, positive,
non-zero numeric string.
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
string ScaleReductFactorString { get; set; }
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Property ScaleReductFactorString As String
    Get
    Set
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
property String^ ScaleReductFactorString {
    String^ get ();
    void set (String^ value);
}
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
abstract ScaleReductFactorString : string with get, set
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

::::: {#ID2RBSection .collapsibleSection}
The format of the scale reduction factor string is a unitless decimal
value such as \"0.99998\".

Changing the **ScaleReductFactorString** property value automatically
changes the
[ScaleReductFactorValue](P_Intergraph_CoordSystems_IProjSpace_ScaleReductFactorValue.htm)
property value. Depending on the currently assigned projection
algorithm, changing the **ScaleReductFactorString** property value may
change additional property values. For algorithms that support the
latitude of true scale parameter, a change in scale reduction factor
typically produces a change in the latitude of true scale and vice
versa.

The
[ProjAlgorithmValue](P_Intergraph_CoordSystems_IProjSpace_ProjAlgorithmValue.htm)
or
[ProjAlgorithmString](P_Intergraph_CoordSystems_IProjSpace_ProjAlgorithmString.htm)
property automatically sets the **ScaleReductFactorString** property to
a predefined default value when the algorithm is set to a value for
which scale reduction factor is a valid parameter. Therefore, resetting
either of these projection algorithm properties after changing the
**ScaleReductFactorString** property value resets the
**ScaleReductFactorString** property to its predefined value.

The following projections preset the **ScaleReductFactorString**
property and do not allow it to be modified directly. For all of these
cases the property is read-only.

::: tableSection
  --------------------------------------
  Bipolar Oblique Conic Conformal
  British National Grid
  Budapest Stereographic
  EOV
  Hungarian Oblique Cylindric
  Krovak
  MK_TM
  Modified Polyconic (IMW Series)
  New Brunswick Stereographic
  New Zealand Map Grid
  New Zealand Transverse Mercator
  RD (Amersfoort)
  SI_TM
  Spherical Mercator for Visualization
  Switzerland LV
  --------------------------------------
:::

These zoned projections also preset the **ScaleReductFactorString**
property. For all of these cases the property is read-only.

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

:::::::: {#ID3RBSection .collapsibleSection}
#### Reference {#reference .subHeading}

::: seeAlsoStyle
[IProjSpace Interface](T_Intergraph_CoordSystems_IProjSpace.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::

::: seeAlsoStyle
[IProjSpace[]{#LST6615089_1}](P_Intergraph_CoordSystems_IProjSpace_GeogRadiusStdCircle.htm)

GeogRadiusStdCircle
:::

::: seeAlsoStyle
[IProjSpace[]{#LST6615089_2}](P_Intergraph_CoordSystems_IProjSpace_LatOfTrueScale.htm)

LatOfTrueScale
:::

::: seeAlsoStyle
[IProjSpace[]{#LST6615089_3}](P_Intergraph_CoordSystems_IProjSpace_ScaleReductFactorValue.htm)

ScaleReductFactorValue
:::
::::::::
::::::::::::::::::::::::::::::
:::::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
