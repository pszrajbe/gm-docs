::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  IGeogSpace[]{#LST1968C513_0}
  GeodeticDatumValue Property

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Sets or returns the horizontal geodetic datum referenced by all of the
reference spaces of the owning
[IRefSpaceMgr](T_Intergraph_CoordSystems_IRefSpaceMgr.htm) interface
using a constant value from an enumeration.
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
CSGeodeticDatumConstants GeodeticDatumValue { get; set; }
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Property GeodeticDatumValue As CSGeodeticDatumConstants
    Get
    Set
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
property CSGeodeticDatumConstants GeodeticDatumValue {
    CSGeodeticDatumConstants get ();
    void set (CSGeodeticDatumConstants value);
}
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
abstract GeodeticDatumValue : CSGeodeticDatumConstants with get, set
```
:::
:::::::::
:::::::::::::::

#### Property Value {#property-value .subHeading}

Type: [CSGeodeticDatumConstants](T_Intergraph_CoordSystems_CSGeodeticDatumConstants.htm)
::::::::::::::::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
The geodetic datum defines the reference ellipsoid. This ellipsoid is
used by many projection algorithms for transforming points between the
geographic and projected reference spaces.

If the geodetic datum is set to user-defined, the ellipsoid can be set
using the
[EllipsoidString](P_Intergraph_CoordSystems_IGeogSpace_EllipsoidString.htm)
or
[EllipsoidValue](P_Intergraph_CoordSystems_IGeogSpace_EllipsoidValue.htm)
property. If the geodetic datum is not user-defined, the ellipsoid is
preset and cannot be changed.

This property cannot be set to the value [csgdUndefined]{.code} as that
would leave the owning
[IRefSpaceMgr](T_Intergraph_CoordSystems_IRefSpaceMgr.htm) in an
unstable condition.

This property cannot be used to specify a named datum from the
*NamedHDatum.ini* configuration file. The
[GeodeticDatumString](P_Intergraph_CoordSystems_IGeogSpace_GeodeticDatumString.htm)
property must be used to specify a named datum. When the
[GeodeticDatumString](P_Intergraph_CoordSystems_IGeogSpace_GeodeticDatumString.htm)
property is used to specify a named datum this property will return the
value [csgdNamed]{.code}, which by itself is an ambiguous definition of
the horizontal geodetic datum. When the value [csgdNamed]{.code} is
obtained, the caller must then reference the
[GeodeticDatumString](P_Intergraph_CoordSystems_IGeogSpace_GeodeticDatumString.htm)
property to obtain a non-ambiguous definition of the geodetic datum.

Setting the projection algorithm to certain values (using the
[IProjSpace](T_Intergraph_CoordSystems_IProjSpace.htm) interface
associated with the same
[IRefSpaceMgr](T_Intergraph_CoordSystems_IRefSpaceMgr.htm) interface
with which the [IGeogSpace](T_Intergraph_CoordSystems_IGeogSpace.htm)
interface in question is associated) causes the geodetic datum to be
preset and unchangeable. These preset systems include:

- ARC (Equal Arc-second Raster Chart/Map)
- British National Grid
- Budapest Stereographic
- EOV
- The three Hungarian Oblique Cylindric systems
- HR_HDKS
- Both Japan Plane Rectangular systems
- KKJ
- MK_TM
- New Brunswick Stereographic (ATS77)
- New Zealand Map Grid
- New Zealand Transverse Mercator
- RD (Amersfoort)
- RT 90
- SI_TM
- Spherical Mercator for Visualization
- State Plane Coordinate System 1927
- SWEREF 99
- Both Swiss LV systems
- Setting the projection algorithm to Gauss-Boaga (Italian zones)
  presets the datum to \"Rome 1940\" from which it may be changed only
  to \"Monte Mario\".
- Setting the projection algorithm to New Brunswick Stereographic
  (NAD83) presets the datum to \"North American 1983\" from which it may
  be changed only to \"NAD83(CSRS)\".
- Setting the projection algorithm to State Plane Coordinate System 1983
  presets the datum to \"North American 1983\" from which it may be
  changed only to \"North American 1983 - HARN\" or to
  \"NAD83(NSRS2007)\".

An exception for these preset systems is that a named datum may be used
with them provided that its base standard datum is the appropriate
preset datum.
:::

::: {#seeAlsoSection .collapsibleAreaRegion}
[![](../icons/SectionExpanded.png){#ID3RBToggle .collapseToggle}See
Also]{.collapsibleRegionTitle onclick="SectionExpandCollapse('ID3RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID3RB', event)"
tabindex="0"}
:::

:::::: {#ID3RBSection .collapsibleSection}
#### Reference {#reference .subHeading}

::: seeAlsoStyle
[IGeogSpace Interface](T_Intergraph_CoordSystems_IGeogSpace.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::

::: seeAlsoStyle
[IGeogSpace[]{#LST1968C513_1}](P_Intergraph_CoordSystems_IGeogSpace_GeodeticDatumString.htm)

GeodeticDatumString
:::
::::::
::::::::::::::::::::::::::
:::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
