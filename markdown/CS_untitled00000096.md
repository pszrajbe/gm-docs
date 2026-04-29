# CSProjectionAlgorithm Constants

### Description

The **CSProjectionAlgorithmConstants** enumeration is used with the
**ProjSpace.ProjAlgorithmVal** property as the list of options available
for defining the algorithm used to transform points between the
geographic and projection reference spaces.

  ---------------------------------------- ----------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  **Constant**                             **Value**   **Meaning**
  ***cspaUndefined***                      0           No algorithm is defined for transforming coordinates between geographic and projection reference spaces. Sometimes refererenced as **Rectangular Grid**.
  ***cspaMercator***                       1           **Mercator** -- conformal and cylindrical; meridians are equally spaced, straight, parallel lines; parallels are unequally spaced, straight, parallel lines which are closest near the Equator; used for navigation and conformal mapping of regions near Equator.
  ***cspaLambert2SP***                     2           **Lambert Conformal Conic (2SP)** -- a Lambert Conformal Conic system defined with two standard parallels at which the scale is true.
  ***cspaNorthPolar***                     3           **North Polar Stereographic**
  ***cspaSouthPolar***                     4           **South Polar Stereographic**
  ***cspaSimpleCylindrical***              5           **Simple Cylindrical** (**Plate Carree**)
  ***cspaTransverseMercator***             6           **Transverse Mercator** -- conformal and cylindrical; used for conformal mapping of regions having predominantly north-south extent.
  ***cspaUniversalTransverseMercator***    8           **Universal Transverse Mercator** -- world-wide system which divides the surface of the Earth into 60 zones, each 6 degrees wide and mapped by the Transverse Mercator projection with a central meridian in the center of the zone. Other parameters are also preset.
  ***cspaIndonesianPoly***                 9           **Indonesian Polyhedric**
  ***cspaSPCS27***                         10          **State Plane Coordinate System 1927**
  ***cspaPolyconic***                      11          **Polyconic** -- based on multiple cones, each tangent to a parallel; central meridian is straight; other meridians are complex curves; parallels are non-concentric circular arcs; scale is true along each parallel and along the central meridian.
  ***cspaAlbers***                         12          **Albers Equal Area** -- conic; distorts scale and distance except along standard parallels; area measurements are not distorted; used for maps of the United States and equal area mapping of regions having predominantly east-west extent.
  ***cspaObliqueMercator***                13          **Oblique Mercator** -- Hotine formula as presented by Snyder; azimuth of central line is defined at the projection center; same azimuth angle is used at skew origin for rectification; False East and False North are with respect to skew origin.
  ***cspaNewZealand***                     14          **New Zealand Map Grid**
  ***cspaVanDerGrinten***                  15          **Van der Grinten**
  ***cspaAzimuthalEquidistant***           19          **Azimuthal Equidistant** -- equidistant - the distance between any two points on a straight line passing through the center of the projection is shown at true scale; can view the entire Earth; used in the polar aspect for maps of polar regions, and the Northern and Southern Hemispheres; sometimes used to show air route distances.
  ***cspaOrthographic***                   20          **Orthographic** -- neither conformal nor equal area; scale is true at the center and along any circle centered on the projection center, but only in the direction of the circumference of the circle; a perspective projection of the globe onto a tangent plane from an infinite distance - it has the look of a globe; all great or small circles are shown as elliptical arcs or straight lines; frequently used for views of the Earth as would be seen from space; can cover no more than one hemisphere at a time.
  ***cspaSPCS83***                         21          **State Plane Coordinate System 1983**
  ***cspaStereographic***                  22          **Stereographic** -- conformal; scale is true only where the central parallel and latitude cross; all great and small circles are shown as circular arcs or straight lines; a perspective projection of the globe onto a tangent (or secant) plane from a point on the surface just opposite the point of tangency or the projection center; used in the polar aspect for topographic maps of polar regions.
  ***cspaGnomonic***                       23          **Gnomonic** -- neither conformal nor equal area; a perspective projection from the center of the globe onto a tangent plane at the central point of the projection; used by navigators and aviators because great-circle paths (shortest distances) are shown as straight lines; scale is true only where the central parallel and meridan cross.
  ***cspaRobinson***                       24          **Robinson** -- based on tables of coordinates, not mathematical formulas; distorts shape, area, scale, and distance in an attempt to balance the errors of projections and "look" right.
  ***cspaCassini***                        25          **Cassini-Soldner** -- cylindrical and equidistant; scale true along central meridian and along any straight line perpendicular to central meridian.
  ***cspaSinusoidal***                     26          **Sinusoidal** -- equal area; has straight parallels at right angles to a straight central meridian; other meridians are sinusoidal curves; scale is true only along the central meridian and the parallels.
  ***cspaLambertAzimuthalEqArea***         27          **Lambert Azimuthal Equal Area** -- equal area; can view the entire Earth; scale is true only at the center but in all directions; frequently used in the polar aspect in atlases for maps of polar regions and of the Northern and Southern Hemispheres; the equatorial aspect is used for atlas maps of the Eastern and Western Hemispheres; the oblique aspect is used for atlas maps of continents and oceans; recommended for equal area maps of regions that are nearly circular.
  ***cspaMillerCyl***                      28          **Miller Cylindrical** -- neither conformal nor equal area; straight meridians and parallels that meet at right angles; shapes and areas are distorted, except at the Equator; directions are true only along the Equator.
  ***cspaBonne***                          29          **Bonne** -- pseudoconic and equal area; free of distortion along the central meridian and the central parallel.
  ***cspaBritNGrid***                      30          **British National Grid** -- grid system using the Transverse Mercator projection with preset parameters; uses Ordnance Survey of Great Britian 1936 datum.
  ***cspaMollweide***                      31          **Mollweide** -- pseudocylindrical and equal area; central meridian is straight; 90th meridians are circular arcs; parallels are straight, but unequally spaced; scale is true only along the standard parallels of 40:44 North and 40:44 South; used for world maps.
  ***cspaLocalSpaceRect***                 32          **Local Space Recatangular**
  ***cspaUniversalPolarStereo***           33          **Universal Polar Stereographic** -- Stereographic projection preset for either the North or South polar region.
  ***cspaRectifiedSkewOrthomorphic***      35          **Rectified Skew Orthomorphic** -- Hotine Oblique Mercator formula; azimuth of central line is defined at the skew origin; same azimuth angle is used at skew origin for rectification; False East and False North are with respect to skew origin.
  ***cspaIMWModPolycon***                  36          **Modified Polyconic (IMW Series)** -- used for quadrangle maps in the International Map of the World series; neither conformal nor equal area.
  ***cspaObliqueLambert***                 37          **Oblique Lambert Conformal Conic**
  ***cspaChamberlinTrimetric***            38          **Chamberlin Trimetric**
  ***cspaCylEquirect***                    39          **Cylindrical Equirectangular** -- meridians are equally spaced; parallels are equally spaced, perpendicular to and with wider spacing than the meridians; often used for siimple outline or index maps.
  ***cspaGeneralPerspective***             40          **General Perspective**
  ***cspaConic***                          41          **Equidistant Conic** (**Simple Conic**) -- neither conformal nor equal area; equally spaced parallels; direction, area, and shape are distorted away from the standard parallels.
  ***cspaStereo3Step***                    42          **Three-Step Stereographic**
  ***cspaGaussKruger3Deg***                43          **Gauss-Kruger (3-degree)** -- limited system of zones predominantly in the eastern hemisphere, each 3 degrees wide and mapped by the Transverse Mercator projection with a central meridian in the center of the zone. Other parameters are also preset.
  ***cspaBIPOCC***                         44          **Bipolar Oblique Conic Conformal** -- conic and conformal; preset parameters; designed specifically for a map of North and South America.
  ***cspaLaborde***                        45          **Laborde** -- oblique projection similar to Oblique Mercator; azimuth of central line is defined at the projection center (origin); False East and False North are with respect to projection origin.
  ***cspaEckertIV***                       46          **Eckert IV** -- used for world maps; pseudocylindrical and equal area; central meridian is straight; the 180th meridians are semi-circles; other meridians are elliptical; scale is true at the central meridian at 40:30 North and South.
  ***cspaSpaceObliqueMercator***           47          **Space Oblique Mercator**
  ***cspaSpaceObliqueMercatorPS***         48          **Space Oblique Mercator - Preset Satellites**
  ***cspaKrovak***                         49          **Krovak**
  ***cspaSwitzerlandLV03***                50          **Switzerland LV03** -- oblique projection with preset parameters; uses CH1903 datum.
  ***cspaSwitzerlandLV95***                51          **Switzerland LV95** -- oblique projection with preset parameters; uses CH1903+ datum.
  ***cspaGaussConformalSA***               52          **Gauss Conformal (South Africa) --** system of zones, each 2 degrees wide and mapped by the Transverse Mercator projection with a central meridian in the center of the zone. Other parameters are also preset.
  ***cspaGaussKruger6Deg***                53          **Gauss-Kruger (6-degree) --** system of zones, each 6 degrees wide and mapped by the Transverse Mercator projection with a central meridian in the center of the zone. Other parameters are also preset.
  ***cspaJapanPlaneRectangularTokyo***     55          **Japan Plane Rectangular (Tokyo)** - zoned system using the Transverse Mercator projection and the Tokyo datum.
  ***cspaNewBrunswickStereoATS77***        56          **New Brunswick Stereographic (ATS77)**
  ***cspaNewBrunswickStereoNAD83***        57          **New Brunswick Stereographic (NAD83)**
  ***cspaJapanPlaneRectangularJGD2000***   58          **Japan Plane Rectangular (JGD2000)**
  ***cspaNewZealandTransverseMercator***   59          **New Zealand Transverse Mercator 2000 (NZTM)**
  ***cspaKKJ***                            60          **KKJ Finnish zoned system**
  ***cspaGaussBoaga***                     61          **Gauss-Boaga Italian zoned system**
  ***cspaSWEREF99***                       62          **SWEREF 99 Swedish zoned system**
  ***cspaHRHDKS***                         63          **HR_HDKS Croatian zoned system**
  ***cspaSITM***                           64          **SI_TM Slovenian system**
  ***cspaMKTM***                           65          **MK_TM Macedonian system**
  ***cspaRT90***                           66          **RT 90 Swedish zoned system**
  ***cspaBudapestStereographic***          67          **Budapest Stereographic**
  ***cspaEOV***                            68          **Egyseges Orszagos Vetuleti (Hungarian)**
  ***cspaHungarianObliqueCylHER***         69          **Hungarian Oblique Cylindric HER**
  ***cspaHungarianObliqueCylHKR***         70          **Hungarian Oblique Cylindric HKR**
  ***cspaHungarianObliqueCylHDR***         71          **Hungarian Oblique Cylindric HDR**
  ***cspaARC***                            72          **NGA Equal Arc-second Raster Chart/Map System**
  ***cspaRDAmersfoort***                   73          **RD (Amersfoort) Dutch system**
  ***cspaLambert1SP***                     74          **Lambert Conformal Conic (1SP)** -- a Lambert Conformal Conic system using a single parallel at the origin and allowing a scale factor to be applied to it.
  ***cspaUTMPrefixedEast***                75          **UTM with Easting Zone Prefix** -- a variation of Universal Transverse Mercator in which the zone number appears in the Easting coordinate.
  ***cspaVisualizationSphMercator***       76          **Spherical Mercator for Visualization** -- a preset system common to many web-based visualization products. The system handles coordinates on the WGS84 ellipsoid by treating them as though they are on a related sphere.
  ---------------------------------------- ----------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
