::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  IProjSpace[]{#LSTB2FF7EDC_0}
  LatOfTrueScale Property

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Sets or returns the latitude of true scale projection parameter using a
double precision value. This property is always in radians with positive
values increasing towards north.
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
double LatOfTrueScale { get; set; }
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Property LatOfTrueScale As Double
    Get
    Set
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
property double LatOfTrueScale {
    double get ();
    void set (double value);
}
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
abstract LatOfTrueScale : float with get, set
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

::: {#ID2RBSection .collapsibleSection}
The **LatOfTrueScale** property may be set or referenced only if the
latitude of true scale parameter is a valid parameter of the currently
assigned projection algorithm. Referencing or attempting to set this
property for non-applicable projection algorithms results in an error.
The latitude of true scale parameter is applicable when the projection
algorithm is defined as Mercator, North or South Polar Stereographic,
Spherical Mercator for Visualization, or Universal Polar Stereographic.
Latitude of true scale is also applicable when the projection algorithm
is defined as Stereographic and the latitude of origin is at either the
north or south pole.

The Universal Polar Stereographic projection presets this parameter
(based upon the chosen hemisphere) and does not accept a change in the
property value. The Spherical Mercator for Visualization projection also
presets this parameter and does not accept a change.

Values accepted by the **LatOfTrueScale** property fall within a preset
range. Values outside of this range produce an error. In this case, the
property retains its last valid value. The preset range varies depending
on the projection algorithm. For example, the North Polar Stereographic
projection algorithm accepts values only within the range of 0 to pi/2
radians. Conversely, the South Polar Stereographic projection algorithm
accepts values only within the range of 0 to -pi/2 radians.

Depending on the currently assigned projection algorithm, changing the
**LatOfTrueScale** property value may change additional property values.
Often a change in the latitude of true scale will produce a change in
the scale reduction factor and vice versa.

The
[ProjAlgorithmValue](P_Intergraph_CoordSystems_IProjSpace_ProjAlgorithmValue.htm)
or
[ProjAlgorithmString](P_Intergraph_CoordSystems_IProjSpace_ProjAlgorithmString.htm)
property automatically sets the **LatOfTrueScale** property to a
predefined default value when the algorithm is set to a value for which
latitude of true scale is a valid parameter. Therefore, resetting either
of these projection algorithm properties after changing the
**LatOfTrueScale** property value resets the **LatOfTrueScale** property
to its predefined value.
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
[IProjSpace Interface](T_Intergraph_CoordSystems_IProjSpace.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::

::: seeAlsoStyle
[IProjSpace[]{#LSTB2FF7EDC_1}](P_Intergraph_CoordSystems_IProjSpace_GeogRadiusStdCircle.htm)

GeogRadiusStdCircle
:::

::: seeAlsoStyle
[IProjSpace[]{#LSTB2FF7EDC_2}](P_Intergraph_CoordSystems_IProjSpace_ScaleReductFactorString.htm)

ScaleReductFactorString
:::

::: seeAlsoStyle
[IProjSpace[]{#LSTB2FF7EDC_3}](P_Intergraph_CoordSystems_IProjSpace_ScaleReductFactorValue.htm)

ScaleReductFactorValue
:::
::::::::
::::::::::::::::::::::::::::
:::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
