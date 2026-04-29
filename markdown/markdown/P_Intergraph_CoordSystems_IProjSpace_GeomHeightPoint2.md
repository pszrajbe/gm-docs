::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  IProjSpace[]{#LST4BED1369_0}
  GeomHeightPoint2 Property

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Sets or returns the geometric height of point 2 projection parameter
using a double precision value in meters, with positive values
increasing towards up. The parameter is the geometric height of the
second of two points used to define the orientation of the X-axis of the
Local Space Rectangular (LSR) projection.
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
double GeomHeightPoint2 { get; set; }
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Property GeomHeightPoint2 As Double
    Get
    Set
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
property double GeomHeightPoint2 {
    double get ();
    void set (double value);
}
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
abstract GeomHeightPoint2 : float with get, set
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
The **GeomHeightPoint2** property can be set or referenced only if the
currently assigned projection algorithm is Local Space Rectangular and
the azimuth definition mode is [csadmByTwoPoints]{.code}. Referencing or
attempting to set the property for non-applicable configurations results
in an error.

Changing the **GeomHeightPoint2** property value may change additional
property values, such as the
[AzimuthAngle](P_Intergraph_CoordSystems_IProjSpace_AzimuthAngle.htm)
property.

The
[ProjAlgorithmValue](P_Intergraph_CoordSystems_IProjSpace_ProjAlgorithmValue.htm)
or
[ProjAlgorithmString](P_Intergraph_CoordSystems_IProjSpace_ProjAlgorithmString.htm)
property automatically sets the **GeomHeightPoint2** property to a
predefined default value when the algorithm is set to a value for which
the geometric height of point 2 is a valid parameter. Therefore,
resetting either of these projection algorithm properties after changing
the **GeomHeightPoint2** property value resets the **GeomHeightPoint2**
property to its predefined value.

For the Local Space Rectangular projection algorithm changing the
azimuth definition mode from [csadmDirect]{.code} to
[csadmByTwoPoints]{.code} causes the **GeomHeightPoint2** property to be
set to the geometric height of a point on the LSR tangent plane one
hundred kilometers away from the origin along the X-axis.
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
[IProjSpace[]{#LST4BED1369_1}](P_Intergraph_CoordSystems_IProjSpace_AzimuthAngle.htm)

AzimuthAngle
:::

::: seeAlsoStyle
[IProjSpace[]{#LST4BED1369_2}](P_Intergraph_CoordSystems_IProjSpace_AzimuthDefinitionMode.htm)

AzimuthDefinitionMode
:::

::: seeAlsoStyle
[IProjSpace[]{#LST4BED1369_3}](P_Intergraph_CoordSystems_IProjSpace_GeomHeightPoint1.htm)

GeomHeightPoint1
:::

::: seeAlsoStyle
[IProjSpace[]{#LST4BED1369_4}](P_Intergraph_CoordSystems_IProjSpace_LatPoint1.htm)

LatPoint1
:::

::: seeAlsoStyle
[IProjSpace[]{#LST4BED1369_5}](P_Intergraph_CoordSystems_IProjSpace_LatPoint2.htm)

LatPoint2
:::

::: seeAlsoStyle
[IProjSpace[]{#LST4BED1369_6}](P_Intergraph_CoordSystems_IProjSpace_LonPoint1.htm)

LonPoint1
:::

::: seeAlsoStyle
[IProjSpace[]{#LST4BED1369_7}](P_Intergraph_CoordSystems_IProjSpace_LonPoint2.htm)

LonPoint2
:::
::::::::::::
::::::::::::::::::::::::::::::::
:::::::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
