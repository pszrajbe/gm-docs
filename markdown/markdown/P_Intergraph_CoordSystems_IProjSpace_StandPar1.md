::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::::::::::::::::::::: pageBody
::::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  IProjSpace[]{#LST34085906_0}
  StandPar1 Property

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Sets or returns the first standard parallel projection parameter value
using a double precision value in radians, where positive values
increase towards north.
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
double StandPar1 { get; set; }
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Property StandPar1 As Double
    Get
    Set
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
property double StandPar1 {
    double get ();
    void set (double value);
}
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
abstract StandPar1 : float with get, set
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

:::: {#ID2RBSection .collapsibleSection}
Valid values accepted by the **StandPar1** property are always in
radians and must fall within the range of -pi/2 to pi/2 radians. Values
outside of this range produce an error. In this case, the property
retains its last valid value. Some projection algorithms may restrict
the range of acceptable values more than others.

The **StandPar1** property can be set or referenced only if the first
standard parallel parameter is a valid parameter of the currently
assigned projection algorithm. Referencing or attempting to set this
property for non-applicable projection algorithms results in an error.
The first standard parallel parameter is applicable when the projection
algorithm is defined as one of the following:

::: tableSection
  -------------------------------
  Albers Equal Area
  Cylindrical Equirectangular
  Equidistant Conic
  Lambert Conformal Conic (2SP)
  -------------------------------
:::

For these cases the **StandPar1** property is read-write.

The first standard parallel parameter is also applicable as read-only
when the projection algorithm is defined as Bipolar Oblique Conic
Conformal, or when the projection algorithm is defined as either of the
State Plane Coordinate Systems and the zone is one of those that uses
the Lambert Conformal Conic projection, or when the projection algorithm
is defined as the ARC system and the zone is not one of the polar zones.

For the Bipolar Oblique Conic Conformal projection, the **StandPar1**
property is the first official standard transformed parallel. For the
Cylindrical Equirectangular projection it is the single standard
parallel. For the non-polar zones of the ARC system this is the single
standard parallel for the zone, also called the zone\'s standard
latitude.

The
[ProjAlgorithmValue](P_Intergraph_CoordSystems_IProjSpace_ProjAlgorithmValue.htm)
or
[ProjAlgorithmString](P_Intergraph_CoordSystems_IProjSpace_ProjAlgorithmString.htm)
property automatically sets the **StandPar1** property to a predefined
default value when the algorithm is set to a value for which the first
standard parallel is a valid parameter. Therefore, resetting either of
these projection algorithm properties after changing the **StandPar1**
property value resets the **StandPar1** property to its predefined
value.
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
[IProjSpace[]{#LST34085906_1}](P_Intergraph_CoordSystems_IProjSpace_StandPar2.htm)

StandPar2
:::
::::::
:::::::::::::::::::::::::::
::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
