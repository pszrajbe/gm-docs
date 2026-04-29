::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  IProjSpace[]{#LSTF35B2620_0}
  AzimuthAngle Property

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Sets or returns the azimuth angle projection parameter using a double
precision value in radians. The value is always measured positive
clockwise from north.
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
double AzimuthAngle { get; set; }
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Property AzimuthAngle As Double
    Get
    Set
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
property double AzimuthAngle {
    double get ();
    void set (double value);
}
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
abstract AzimuthAngle : float with get, set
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
The **AzimuthAngle** property applies to certain oblique projection
algorithms where it defines the azimuth of the central line of the
projection and to the Local Space Rectangular (LSR) projection where it
defines the azimuth of the projection\'s X-axis. Referencing or
attempting to set this property for non-applicable projection algorithms
results in an error. For the Laborde, Oblique Mercator, preset Hungarian
(EOV and Oblique Cylindric), and preset Switzerland LV projection
algorithms the azimuth is defined at the map center. For the Rectified
Skew Orthomorphic projection algorithm the azimuth is defined at the
skew origin. For the Local Space Rectangular projection algorithm the
azimuth is defined at the projection origin.

Depending on the currently assigned projection algorithm, changing the
**AzimuthAngle** property value may change additional property values.

For the Local Space Rectangular and Oblique Mercator projection
algorithms the **AzimuthAngle** property is read-write when the value of
the
[AzimuthDefinitionMode](P_Intergraph_CoordSystems_IProjSpace_AzimuthDefinitionMode.htm)
property is [csadmDirect]{.code} and is read-only when the value of the
[AzimuthDefinitionMode](P_Intergraph_CoordSystems_IProjSpace_AzimuthDefinitionMode.htm)
property is [csadmByTwoPoints]{.code}.

For both Switzerland LV projection algorithms and for any of the preset
Hungarian projections the **AzimuthAngle** property is preset to the
radian equivalent of 90 degrees and is read-only.

For each of the two State Plane Coordinate System projections this
property is available in the single case of the Alaska 1 zone, where the
underlying projection algorithm is Oblique Mercator, the azimuth is
defined at the map center, and the property is read-only.

The
[ProjAlgorithmValue](P_Intergraph_CoordSystems_IProjSpace_ProjAlgorithmValue.htm)
or
[ProjAlgorithmString](P_Intergraph_CoordSystems_IProjSpace_ProjAlgorithmString.htm)
property automatically sets the **AzimuthAngle** property to a
predefined default value when the algorithm is set to a value for which
azimuth angle is a valid parameter. Therefore, resetting either of these
projection algorithm properties after changing the **AzimuthAngle**
property value resets the **AzimuthAngle** property to its predefined
value.
:::

::: {#seeAlsoSection .collapsibleAreaRegion}
[![](../icons/SectionExpanded.png){#ID3RBToggle .collapseToggle}See
Also]{.collapsibleRegionTitle onclick="SectionExpandCollapse('ID3RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID3RB', event)"
tabindex="0"}
:::

:::::::::::: {#ID3RBSection .collapsibleSection}
#### Reference {#reference .subHeading}

::: seeAlsoStyle
[IProjSpace Interface](T_Intergraph_CoordSystems_IProjSpace.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::

::: seeAlsoStyle
[IProjSpace[]{#LSTF35B2620_1}](P_Intergraph_CoordSystems_IProjSpace_AzimuthDefinitionMode.htm)

AzimuthDefinitionMode
:::

::: seeAlsoStyle
[IProjSpace[]{#LSTF35B2620_2}](P_Intergraph_CoordSystems_IProjSpace_GeomHeightPoint1.htm)

GeomHeightPoint1
:::

::: seeAlsoStyle
[IProjSpace[]{#LSTF35B2620_3}](P_Intergraph_CoordSystems_IProjSpace_GeomHeightPoint2.htm)

GeomHeightPoint2
:::

::: seeAlsoStyle
[IProjSpace[]{#LSTF35B2620_4}](P_Intergraph_CoordSystems_IProjSpace_LatPoint1.htm)

LatPoint1
:::

::: seeAlsoStyle
[IProjSpace[]{#LSTF35B2620_5}](P_Intergraph_CoordSystems_IProjSpace_LatPoint2.htm)

LatPoint2
:::

::: seeAlsoStyle
[IProjSpace[]{#LSTF35B2620_6}](P_Intergraph_CoordSystems_IProjSpace_LonPoint1.htm)

LonPoint1
:::

::: seeAlsoStyle
[IProjSpace[]{#LSTF35B2620_7}](P_Intergraph_CoordSystems_IProjSpace_LonPoint2.htm)

LonPoint2
:::
::::::::::::
::::::::::::::::::::::::::::::::
:::::::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
