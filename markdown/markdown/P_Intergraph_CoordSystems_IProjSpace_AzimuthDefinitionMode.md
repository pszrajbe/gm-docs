::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  IProjSpace[]{#LSTB39E7C6D_0}
  AzimuthDefinitionMode Property

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Sets or returns the azimuth definition mode projection parameter using a
constant value. The parameter specifies how the azimuth of the central
line is defined for oblique projection algorithms or how the azimuth of
the X-axis is defined for the Local Space Rectangular projection
algorithm.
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
CSAzimuthDefinitionModeConstants AzimuthDefinitionMode { get; set; }
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Property AzimuthDefinitionMode As CSAzimuthDefinitionModeConstants
    Get
    Set
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
property CSAzimuthDefinitionModeConstants AzimuthDefinitionMode {
    CSAzimuthDefinitionModeConstants get ();
    void set (CSAzimuthDefinitionModeConstants value);
}
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
abstract AzimuthDefinitionMode : CSAzimuthDefinitionModeConstants with get, set
```
:::
:::::::::
:::::::::::::::

#### Property Value {#property-value .subHeading}

Type: [CSAzimuthDefinitionModeConstants](T_Intergraph_CoordSystems_CSAzimuthDefinitionModeConstants.htm)
::::::::::::::::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
The **AzimuthDefinitionMode** property is applicable to only those
projection algorithms for which the
[AzimuthAngle](P_Intergraph_CoordSystems_IProjSpace_AzimuthAngle.htm)
property is applicable. Referencing or attempting to set this property
for non-applicable projection algorithms results in an error.

Depending on the currently assigned projection algorithm, changing the
**AzimuthDefinitionMode** property value may change additional property
values.

For the Local Space Rectangular and Oblique Mercator projection
algorithms the **AzimuthDefinitionMode** property is read-write and the
valid values are [csadmDirect]{.code} and [csadmByTwoPoints]{.code}.

For the Laborde, Rectified Skew Orthomorphic, Hungarian EOV and Oblique
Cylindric, and Switzerland LV projection algorithms the
**AzimuthDefinitionMode** property is preset to [csadmDirect]{.code} and
is read-only.

For each of the two State Plane Coordinate System projections this
property is available in the single case of the Alaska 1 zone, where the
underlying projection algorithm is Oblique Mercator, the azimuth
definition mode is [csadmDirect]{.code}, and the property is read-only.

The
[ProjAlgorithmValue](P_Intergraph_CoordSystems_IProjSpace_ProjAlgorithmValue.htm)
or
[ProjAlgorithmString](P_Intergraph_CoordSystems_IProjSpace_ProjAlgorithmString.htm)
property automatically sets the **AzimuthDefinitionMode** property to a
predefined default value when the algorithm is set to a value for which
azimuth definition mode is a valid parameter. Therefore, resetting
either of these projection algorithm properties after changing the
**AzimuthDefinitionMode** property value resets the
**AzimuthDefinitionMode** property to its predefined default value.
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
[IProjSpace[]{#LSTB39E7C6D_1}](P_Intergraph_CoordSystems_IProjSpace_AzimuthAngle.htm)

AzimuthAngle
:::

::: seeAlsoStyle
[IProjSpace[]{#LSTB39E7C6D_2}](P_Intergraph_CoordSystems_IProjSpace_GeomHeightPoint1.htm)

GeomHeightPoint1
:::

::: seeAlsoStyle
[IProjSpace[]{#LSTB39E7C6D_3}](P_Intergraph_CoordSystems_IProjSpace_GeomHeightPoint2.htm)

GeomHeightPoint2
:::

::: seeAlsoStyle
[IProjSpace[]{#LSTB39E7C6D_4}](P_Intergraph_CoordSystems_IProjSpace_LatPoint1.htm)

LatPoint1
:::

::: seeAlsoStyle
[IProjSpace[]{#LSTB39E7C6D_5}](P_Intergraph_CoordSystems_IProjSpace_LatPoint2.htm)

LatPoint2
:::

::: seeAlsoStyle
[IProjSpace[]{#LSTB39E7C6D_6}](P_Intergraph_CoordSystems_IProjSpace_LonPoint1.htm)

LonPoint1
:::

::: seeAlsoStyle
[IProjSpace[]{#LSTB39E7C6D_7}](P_Intergraph_CoordSystems_IProjSpace_LonPoint2.htm)

LonPoint2
:::
::::::::::::
::::::::::::::::::::::::::::::::
:::::::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
