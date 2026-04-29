::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::::::::::::::::::: pageBody
::::::::::::::::::::::::: {#TopicContent .topicContent}
+-----------------------------------------------------------------------+
| # CSProjectionAlgorithmConstants Enumeration                          |
+-----------------------------------------------------------------------+

[]{.introStyle}

::: summary
The **CSProjectionAlgorithmConstants** enumeration is used with the
[IProjSpace](T_Intergraph_CoordSystems_IProjSpace.htm) interface\'s
[ProjAlgorithmValue](P_Intergraph_CoordSystems_IProjSpace_ProjAlgorithmValue.htm)
property as the list of options available for defining the algorithm
used to transform points between the geographic and projection reference
spaces.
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
public enum CSProjectionAlgorithmConstants
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Public Enumeration CSProjectionAlgorithmConstants
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
public enum class CSProjectionAlgorithmConstants
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
type CSProjectionAlgorithmConstants
```
:::
:::::::::
:::::::::::::::
::::::::::::::::

::::: {#enumerationSection}
::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Members]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
      Member name                                     Value   Description
  --- ----------------------------------------------- ------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
      [cspaUndefined]{.selflink}                      0       No algorithm is defined for transforming coordinates between geographic and projection reference spaces. Sometimes referenced as **Rectangular Grid**.
      [cspaMercator]{.selflink}                       1       **Mercator** - conformal and cylindrical; meridians are equally spaced, straight, parallel lines; parallels are unequally spaced, straight, parallel lines which are closest near the Equator; used for navigation and conformal mapping of regions near Equator.
      [cspaLambert2SP]{.selflink}                     2       **Lambert Conformal Conic (2SP)** - area and shape are distorted away from the two standard parallels; conformal except at the poles.
      [cspaNorthPolar]{.selflink}                     3       **North Polar Stereographic**
      [cspaSouthPolar]{.selflink}                     4       **South Polar Stereographic**
      [cspaSimpleCylindrical]{.selflink}              5       **Simple Cylindrical** (Plate Carree)
      [cspaTransverseMercator]{.selflink}             6       **Transverse Mercator** - conformal and cylindrical; used for conformal mapping of regions having predominantly north-south extent.
      [cspaUniversalTransverseMercator]{.selflink}    8       **Universal Transverse Mercator** - world-wide system that divides the surface of the Earth into 60 zones, each 6 degrees wide and mapped by the Transverse Mercator projection with a central meridian in the center of the zone. Other parameters are also preset.
      [cspaIndonesianPoly]{.selflink}                 9       **Indonesian Polyhedric**
      [cspaSPCS27]{.selflink}                         10      **State Plane Coordinate System 1927**
      [cspaPolyconic]{.selflink}                      11      **Polyconic** - based on multiple cones, each tangent to a parallel; central meridian is straight; other meridians are complex curves; parallels are non-concentric circular arcs; scale is true along each parallel and along the central meridian.
      [cspaAlbers]{.selflink}                         12      **Albers Equal Area** - conic; distorts scale and distance except along standard parallels; area measurements are not distorted; used for maps of the United States and equal area mapping of regions having predominantly east-west extent.
      [cspaObliqueMercator]{.selflink}                13      **Oblique Mercator** - Hotine formula as presented by Snyder; azimuth of central line is defined at the projection center; same azimuth angle is used at skew origin for rectification; False East and False North are with respect to skew origin.
      [cspaNewZealand]{.selflink}                     14      **New Zealand Map Grid** - preset grid system using Geodetic Datum 1949.
      [cspaVanDerGrinten]{.selflink}                  15      **Van der Grinten**
      [cspaAzimuthalEquidistant]{.selflink}           19      **Azimuthal Equidistant** - equidistant - the distance between any two points on a straight line passing through the center of the projection is shown at true scale; can view the entire Earth; used in the polar aspect for maps of polar regions, and the Northern and Southern Hemispheres; sometimes used to show air route distances.
      [cspaOrthographic]{.selflink}                   20      **Orthographic** - neither conformal nor equal area; scale is true at the center and along any circle centered on the projection center, but only in the direction of the circumference of the circle; a perspective projection of the globe onto a tangent plane from an infinite distance - it has the look of a globe; all great or small circles are shown as elliptical arcs or straight lines; frequently used for views of the Earth as would be seen from space; can cover no more than one hemisphere at a time.
      [cspaSPCS83]{.selflink}                         21      **State Plane Coordinate System 1983**
      [cspaStereographic]{.selflink}                  22      **Stereographic** - conformal; scale is true only along a circle concentric about the projection center; all great and small circles are shown as circular arcs or straight lines; a perspective projection of the globe onto a tangent (or secant) plane from a point on the surface just opposite the point of tangency or the projection center; used in the polar aspect for topographic maps of polar regions.
      [cspaGnomonic]{.selflink}                       23      **Gnomonic** - neither conformal nor equal area; a perspective projection from the center of the globe onto a tangent plane at the central point of the projection; used by navigators and aviators because great-circle paths (shortest distances) are shown as straight lines; scale is true only where the central parallel and meridian cross.
      [cspaRobinson]{.selflink}                       24      **Robinson** - based on tables of coordinates, not mathematical formulas; distorts shape, area, scale, and distance in an attempt to balance the errors of projections and \"look\" right.
      [cspaCassini]{.selflink}                        25      **Cassini-Soldner** - cylindrical and equidistant; scale true along central meridian and along any straight line perpendicular to central meridian.
      [cspaSinusoidal]{.selflink}                     26      **Sinusoidal** - equal area; has straight parallels at right angles to a straight central meridian; other meridians are sinusoidal curves; scale is true only along the central meridian and the parallels.
      [cspaLambertAzimuthalEqArea]{.selflink}         27      **Lambert Azimuthal Equal Area** - equal area; can view the entire Earth; scale is true only at the center but in all directions; frequently used in the polar aspect in atlases for maps of polar regions and of the Northern and Southern Hemispheres; the equatorial aspect is used for atlas maps of the Eastern and Western Hemispheres; the oblique aspect is used for atlas maps of continents and oceans; recommended for equal area maps of regions that are nearly circular.
      [cspaMillerCyl]{.selflink}                      28      **Miller Cylindrical** - neither conformal nor equal area; straight meridians and parallels that meet at right angles; shapes and areas are distorted, except at the Equator; directions are true only along the Equator.
      [cspaBonne]{.selflink}                          29      **Bonne** - pseudoconic and equal area; free of distortion along the central meridian and the central parallel.
      [cspaBritNGrid]{.selflink}                      30      **British National Grid** - grid system using the Transverse Mercator projection with preset parameters; uses Ordnance Survey of Great Britian 1936 geodetic datum.
      [cspaMollweide]{.selflink}                      31      **Mollweide** - pseudocylindrical and equal area; central meridian is straight; 90th meridians are circular arcs; parallels are straight, but unequally spaced; scale is true only along the standard parallels of 40:44 North and 40:44 South; used for world maps.
      [cspaLocalSpaceRect]{.selflink}                 32      **Local Space Rectangular**
      [cspaUniversalPolarStereo]{.selflink}           33      **Universal Polar Stereographic** - Stereographic projection preset for either the North or South polar region.
      [cspaRectifiedSkewOrthomorphic]{.selflink}      35      **Rectified Skew Orthomorphic** - Hotine Oblique Mercator formula; azimuth of central line is defined at the skew origin; same azimuth angle is used at skew origin for rectification; False East and False North are with respect to skew origin.
      [cspaIMWModPolycon]{.selflink}                  36      **Modified Polyconic (IMW Series)** - used for quadrangle maps in the International Map of the World series; neither conformal nor equal area.
      [cspaObliqueLambert]{.selflink}                 37      **Oblique Lambert Conformal Conic** - oblique conic system that may be loaded from a Modular GIS Environment (MGE) design file. This projection cannot be defined directly through this coordinate systems public API.
      [cspaChamberlinTrimetric]{.selflink}            38      **Chamberlin Trimetric** - this system may be loaded from a Modular GIS Environment (MGE) design file; it cannot be defined directly through this coordinate systems public API.
      [cspaCylEquirect]{.selflink}                    39      **Cylindrical Equirectangular** - meridians are equally spaced; parallels are equally spaced, perpendicular to and with wider spacing than the meridians; often used for simple outline or index maps.
      [cspaGeneralPerspective]{.selflink}             40      **General Perspective** - this system may be loaded from a Modular GIS Environment (MGE) design file; it cannot be defined directly through this coordinate systems public API.
      [cspaConic]{.selflink}                          41      **Equidistant Conic (Simple Conic)** - neither conformal nor equal area; equally spaced parallels; direction, area, and shape are distorted away from the standard parallels.
      [cspaStereo3Step]{.selflink}                    42      **Three-Step Stereographic** - transforms coordinates to a conformal sphere prior to using spherical equations. May be used where \"Double Stereographic\" is specified.
      [cspaGaussKruger3Deg]{.selflink}                43      **Gauss-Kruger (3-degree)** - limited system of zones predominantly in the eastern hemisphere, each 3 degrees wide and mapped by the Transverse Mercator projection with a central meridian in the center of the zone. Other parameters are also preset.
      [cspaBIPOCC]{.selflink}                         44      **Bipolar Oblique Conic Conformal** - conic and conformal; preset parameters; designed specifically for a map of North and South America.
      [cspaLaborde]{.selflink}                        45      **Laborde** - oblique projection similar to Oblique Mercator; azimuth of central line is defined at the projection center (origin); False East and False North are with respect to projection origin.
      [cspaEckertIV]{.selflink}                       46      **Eckert IV** - used for world maps; pseudocylindrical and equal area; central meridian is straight; the 180th meridians are semi-circles; other meridians are elliptical; scale is true at the central meridian at 40:30 North and South.
      [cspaSpaceObliqueMercator]{.selflink}           47      **Space Oblique Mercator** - this system may be loaded from a Modular GIS Environment (MGE) design file; it cannot be defined directly through this coordinate systems public API.
      [cspaSpaceObliqueMercatorPS]{.selflink}         48      **Space Oblique Mercator (Preset Satellites)** - this system may be loaded from a Modular GIS Environment (MGE) design file; it cannot be defined directly through this coordinate systems public API.
      [cspaKrovak]{.selflink}                         49      **Krovak** - preset Czech oblique conic projection.
      [cspaSwitzerlandLV03]{.selflink}                50      **Switzerland LV03** - oblique projection with preset parameters; uses CH1903 geodetic datum.
      [cspaSwitzerlandLV95]{.selflink}                51      **Switzerland LV95** - oblique projection with preset parameters; uses CH1903+ geodetic datum.
      [cspaGaussConformalSA]{.selflink}               52      **Gauss Conformal (South Africa)** - system of zones, each 2 degrees wide and mapped by the Transverse Mercator projection with a central meridian in the center of the zone. Other parameters are also preset.
      [cspaGaussKruger6Deg]{.selflink}                53      **Gauss-Kruger (6-degree)** - system of zones, each 6 degrees wide and mapped by the Transverse Mercator projection with a central meridian in the center of the zone. Other parameters are also preset.
      [cspaJapanPlaneRectangularTokyo]{.selflink}     55      **Japan Plane Rectangular (Tokyo)** - zoned system using the Transverse Mercator projection and the Tokyo geodetic datum.
      [cspaNewBrunswickStereoATS77]{.selflink}        56      **New Brunswick Stereographic (ATS77)** - preset stereographic system using the Average Terrestrial System 1977 geodetic datum.
      [cspaNewBrunswickStereoNAD83]{.selflink}        57      **New Brunswick Stereographic (NAD83)** - preset stereographic system using either the North American 1983 or NAD83(CSRS) geodetic datum.
      [cspaJapanPlaneRectangularJGD2000]{.selflink}   58      **Japan Plane Rectangular (JGD2000)** - zoned system using the Transverse Mercator projection and the Japan Geodetic Datum 2000.
      [cspaNewZealandTransverseMercator]{.selflink}   59      **New Zealand Transverse Mercator 2000** - preset Transverse Mercator system using New Zealand Geodetic Datum 2000.
      [cspaKKJ]{.selflink}                            60      **KKJ (Finnish zones)** - zoned system using the Transverse Mercator projection and the Kartastokoordinaattijarjestelma geodetic datum.
      [cspaGaussBoaga]{.selflink}                     61      **Gauss-Boaga (Italian zones)** - zoned system using the Transverse Mercator projection and either the Rome 1940 or Monte Mario geodetic datum.
      [cspaSWEREF99]{.selflink}                       62      **SWEREF 99** - zoned Swedish system using the Transverse Mercator projection and the SWEREF 99 geodetic datum.
      [cspaHRHDKS]{.selflink}                         63      **HR_HDKS** - zoned Croatian system using the Transverse Mercator projection and the HDKS (HR1901) geodetic datum.
      [cspaSITM]{.selflink}                           64      **SI_TM** - Slovenian grid system using the Transverse Mercator projection and the D48 geodetic datum.
      [cspaMKTM]{.selflink}                           65      **MK_TM** - Macedonian grid system using the Transverse Mercator projection and the MK geodetic datum.
      [cspaRT90]{.selflink}                           66      **RT 90** - zoned Swedish system using the Transverse Mercator projection and the Swedish RT90 geodetic datum.
      [cspaBudapestStereographic]{.selflink}          67      **Budapest Stereographic** - preset stereographic system using the Hungarian Stereo Datum 1863.
      [cspaEOV]{.selflink}                            68      **EOV** - (Egyseges Orszagos Vetuleti) oblique projection with preset parameters; uses Hungarian Datum 1972.
      [cspaHungarianObliqueCylHER]{.selflink}         69      **Hungarian Oblique Cylindric HER** - oblique projection with preset parameters; uses Hungarian Fasching 1909 geodetic datum.
      [cspaHungarianObliqueCylHKR]{.selflink}         70      **Hungarian Oblique Cylindric HKR** - oblique projection with preset parameters; uses Hungarian Fasching 1909 geodetic datum.
      [cspaHungarianObliqueCylHDR]{.selflink}         71      **Hungarian Oblique Cylindric HDR** - oblique projection with preset parameters; uses Hungarian Fasching 1909 geodetic datum.
      [cspaARC]{.selflink}                            72      **ARC (Equal Arc-second Raster Chart/Map)** - NGA preset zoned system using Azimuthal Equidistant projection for polar zones and Cylindrical Equirectangular for non-polar zones; uses WGS84 geodetic datum.
      [cspaRDAmersfoort]{.selflink}                   73      **RD (Amersfoort)** - preset stereographic system using the Amersfoort geodetic datum.
      [cspaLambert1SP]{.selflink}                     74      **Lambert Conformal Conic (1SP)** - a Lambert Conformal Conic system using a single parallel at the origin and allowing a scale factor to be applied to it.
      [cspaUTMPrefixedEast]{.selflink}                75      **UTM with Easting Zone Prefix** - a variation of Universal Transverse Mercator in which the zone number appears in the Easting Coordinate.
      [cspaVisualizationSphMercator]{.selflink}       76      **Spherical Mercator for Visualization** - preset system common to many web-based visualization products. The system handles coordinates on the WGS84 ellipsoid by treating them as though they are on a related sphere.
      [cspaRCJubailPlantGrid]{.selflink}              77      **RC Jubail Plant Grid** - preset grid system adjusted to earth via multiple steps that include a highly-localized polynomial generated from control points.
:::
:::::

::: {#seeAlsoSection .collapsibleAreaRegion}
[![](../icons/SectionExpanded.png){#ID3RBToggle .collapseToggle}See
Also]{.collapsibleRegionTitle onclick="SectionExpandCollapse('ID3RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID3RB', event)"
tabindex="0"}
:::

:::: {#ID3RBSection .collapsibleSection}
#### Reference {#reference .subHeading}

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::
::::
:::::::::::::::::::::::::
::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
