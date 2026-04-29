::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  IProjSpace[]{#LST2D7D5007_0}
  LonPoint2 Property

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Sets or returns the longitude of point 2 projection parameter using a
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
double LonPoint2 { get; set; }
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Property LonPoint2 As Double
    Get
    Set
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
property double LonPoint2 {
    double get ();
    void set (double value);
}
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
abstract LonPoint2 : float with get, set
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
The **LonPoint2** property can be set or referenced only if the
longitude of point 2 parameter is a valid parameter of the currently
assigned projection algorithm. Referencing or attempting to set the
property for non-applicable projection algorithms results in an error.
The longitude of point 2 parameter is applicable when the projection
algorithm is defined as Local Space Rectangular (LSR) or Oblique
Mercator and the azimuth definition mode is [csadmByTwoPoints]{.code}.
For these cases, the **LonPoint2** property is read-write. The property
is also applicable as read-only when the projection algorithm is defined
as Bipolar Oblique Conic Conformal.

For the Local Space Rectangular projection, this parameter is the
longitude of the second of two points used to define the orientation of
the X-axis.

For the Oblique Mercator projection, this parameter is the longitude of
the second of two points used to define the oblique central line.

For the Bipolar Oblique Conic Conformal projection, this parameter is
the longitude of pole B, the northeast pole. For this projection the
parameter is preset and cannot be changed.

Valid values accepted by the **LonPoint2** property are always in
radians and must fall within the range of -2pi to 2pi radians. Values
outside of this range produce an error. In this case, the property
retains its last valid value. With one exception, the **LonPoint2**
property normalizes values set between pi and 2pi and between -pi and
-2pi to fall within the -pi to pi radian interval and stores the
normalized value. The exception is that no such normalization occurs for
the Oblique Mercator projection when the two points used to define the
oblique central line span across the 180 degree (-pi or pi) meridian.

Depending on the currently assigned projection algorithm, changing the
**LonPoint2** property value may change additional property values, such
as the
[AzimuthAngle](P_Intergraph_CoordSystems_IProjSpace_AzimuthAngle.htm)
property.

The
[ProjAlgorithmValue](P_Intergraph_CoordSystems_IProjSpace_ProjAlgorithmValue.htm)
or
[ProjAlgorithmString](P_Intergraph_CoordSystems_IProjSpace_ProjAlgorithmString.htm)
property automatically sets the **LonPoint2** property to a predefined
default value when the algorithm is set to a value for which the
longitude of point 2 is a valid parameter. Therefore, resetting either
of these projection algorithm properties after changing the
**LonPoint2** property value resets the **LonPoint2** property to its
predefined value.

For the Local Space Rectangular projection algorithm, changing the
azimuth definition mode from [csadmDirect]{.code} to
[csadmByTwoPoints]{.code} causes the **LonPoint2** property to be set to
the longitude of a point on the LSR tangent plane one hundred kilometers
away from the origin along the X-axis.

For the Oblique Mercator projection algorithm, changing the azimuth
definition mode from [csadmDirect]{.code} to [csadmByTwoPoints]{.code}
causes the **LonPoint2** property to be set to the longitude of a point
one hundred kilometers away from the map center point along the oblique
central line in the direction indicated by the defining azimuth.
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
[IProjSpace[]{#LST2D7D5007_1}](P_Intergraph_CoordSystems_IProjSpace_AzimuthAngle.htm)

AzimuthAngle
:::

::: seeAlsoStyle
[IProjSpace[]{#LST2D7D5007_2}](P_Intergraph_CoordSystems_IProjSpace_AzimuthDefinitionMode.htm)

AzimuthDefinitionMode
:::

::: seeAlsoStyle
[IProjSpace[]{#LST2D7D5007_3}](P_Intergraph_CoordSystems_IProjSpace_GeomHeightPoint1.htm)

GeomHeightPoint1
:::

::: seeAlsoStyle
[IProjSpace[]{#LST2D7D5007_4}](P_Intergraph_CoordSystems_IProjSpace_GeomHeightPoint2.htm)

GeomHeightPoint2
:::

::: seeAlsoStyle
[IProjSpace[]{#LST2D7D5007_5}](P_Intergraph_CoordSystems_IProjSpace_LatPoint1.htm)

LatPoint1
:::

::: seeAlsoStyle
[IProjSpace[]{#LST2D7D5007_6}](P_Intergraph_CoordSystems_IProjSpace_LatPoint2.htm)

LatPoint2
:::

::: seeAlsoStyle
[IProjSpace[]{#LST2D7D5007_7}](P_Intergraph_CoordSystems_IProjSpace_LonPoint1.htm)

LonPoint1
:::
::::::::::::
::::::::::::::::::::::::::::::::
:::::::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
