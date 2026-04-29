::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  IProjSpace[]{#LST471B129C_0}
  GeogRadiusStdCircle Property

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Sets or returns the geographic radius of standard circle projection
parameter using a double precision value in radians. This parameter is
the radius of the circle where the projection surface is tangent to or
secant to the ellipsoid, expressed as an angular (geographic) distance.
Scale is true along this standard circle.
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
double GeogRadiusStdCircle { get; set; }
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Property GeogRadiusStdCircle As Double
    Get
    Set
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
property double GeogRadiusStdCircle {
    double get ();
    void set (double value);
}
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
abstract GeogRadiusStdCircle : float with get, set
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
The **GeogRadiusStdCircle** property may be set or referenced only if
the geographic radius of standard circle parameter is a valid parameter
of the currently assigned projection algorithm. Referencing or
attempting to set this property for non-applicable projection algorithms
results in an error. The geographic radius of standard circle parameter
is applicable when the projection algorithm is defined as North or South
Polar Stereographic, Stereographic, or Universal Polar Stereographic.

The Universal Polar Stereographic projection presets the
**GeogRadiusStdCircle** property. For this projection the property is
read-only.

Values accepted by the **GeogRadiusStdCircle** property must fall within
the range of 0 to pi/2 radians. Values outside of this range produce an
error.

Changing the **GeogRadiusStdCircle** property value produces a change in
the scale reduction factor and vice versa.

The
[ProjAlgorithmValue](P_Intergraph_CoordSystems_IProjSpace_ProjAlgorithmValue.htm)
or
[ProjAlgorithmString](P_Intergraph_CoordSystems_IProjSpace_ProjAlgorithmString.htm)
property automatically sets the **GeogRadiusStdCircle** property to a
predefined default value when the algorithm is set to a value for which
geographic radius of standard circle is a valid parameter. Therefore,
resetting either of these projection algorithm properties after changing
the **GeogRadiusStdCircle** property value resets the
**GeogRadiusStdCircle** property to its predefined value.

For the North or South Polar Stereographic and Universal Polar
Stereographic projections, and for the Stereographic projection when its
origin is at either pole, the standard circle is a parallel of latitude
and thus both the geographic radius of standard circle and latitude of
true scale parameters apply to the projection. In those cases they are
just two different ways of defining the circle. When the Stereographic
projection is defined with a non-polar origin then only the geographic
radius of standard circle parameter can be used.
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
[IProjSpace[]{#LST471B129C_1}](P_Intergraph_CoordSystems_IProjSpace_ScaleReductFactorString.htm)

ScaleReductFactorString
:::

::: seeAlsoStyle
[IProjSpace[]{#LST471B129C_2}](P_Intergraph_CoordSystems_IProjSpace_ScaleReductFactorValue.htm)

ScaleReductFactorValue
:::

::: seeAlsoStyle
[IProjSpace[]{#LST471B129C_3}](P_Intergraph_CoordSystems_IProjSpace_LatOfTrueScale.htm)

LatOfTrueScale
:::
::::::::
::::::::::::::::::::::::::::
:::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
