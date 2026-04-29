::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::: pageBody
::::::::: {#TopicContent .topicContent}
+-----------------------------------------------------------------------+
| # IProjSpace Properties                                               |
+-----------------------------------------------------------------------+

[]{.introStyle}

The [IProjSpace](T_Intergraph_CoordSystems_IProjSpace.htm) type exposes
the following members.

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID0RBToggle
.collapseToggle}Properties]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID0RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID0RB', event)"
tabindex="0"}
:::

::: {#ID0RBSection .collapsibleSection}
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------+
|                                                       | Name                                                                                        | Description                                                                         |
+=======================================================+=============================================================================================+=====================================================================================+
| ![Public                                              | [AzimuthAngle](P_Intergraph_CoordSystems_IProjSpace_AzimuthAngle.htm)                       | ::: summary                                                                         |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Sets or returns the azimuth angle projection parameter using a double precision     |
|                                                       |                                                                                             | value in radians. The value is always measured positive clockwise from north.       |
|                                                       |                                                                                             | :::                                                                                 |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------+
| ![Public                                              | [AzimuthDefinitionMode](P_Intergraph_CoordSystems_IProjSpace_AzimuthDefinitionMode.htm)     | ::: summary                                                                         |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Sets or returns the azimuth definition mode projection parameter using a constant   |
|                                                       |                                                                                             | value. The parameter specifies how the azimuth of the central line is defined for   |
|                                                       |                                                                                             | oblique projection algorithms or how the azimuth of the X-axis is defined for the   |
|                                                       |                                                                                             | Local Space Rectangular projection algorithm.                                       |
|                                                       |                                                                                             | :::                                                                                 |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------+
| ![Public                                              | [FalseX](P_Intergraph_CoordSystems_IProjSpace_FalseX.htm)                                   | ::: summary                                                                         |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Sets or returns the false X projection parameter using a double precision value in  |
|                                                       |                                                                                             | meters.                                                                             |
|                                                       |                                                                                             | :::                                                                                 |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------+
| ![Public                                              | [FalseY](P_Intergraph_CoordSystems_IProjSpace_FalseY.htm)                                   | ::: summary                                                                         |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Sets or returns the false Y projection parameter using a double precision value in  |
|                                                       |                                                                                             | meters.                                                                             |
|                                                       |                                                                                             | :::                                                                                 |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------+
| ![Public                                              | [GeogRadiusStdCircle](P_Intergraph_CoordSystems_IProjSpace_GeogRadiusStdCircle.htm)         | ::: summary                                                                         |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Sets or returns the geographic radius of standard circle projection parameter using |
|                                                       |                                                                                             | a double precision value in radians. This parameter is the radius of the circle     |
|                                                       |                                                                                             | where the projection surface is tangent to or secant to the ellipsoid, expressed as |
|                                                       |                                                                                             | an angular (geographic) distance. Scale is true along this standard circle.         |
|                                                       |                                                                                             | :::                                                                                 |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------+
| ![Public                                              | [GeomHeightOrigin](P_Intergraph_CoordSystems_IProjSpace_GeomHeightOrigin.htm)               | ::: summary                                                                         |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Sets or returns the geometric height of origin projection parameter using a double  |
|                                                       |                                                                                             | precision value in meters, with positive values increasing towards up. The          |
|                                                       |                                                                                             | parameter is the height of the projection\'s geographic origin above the reference  |
|                                                       |                                                                                             | ellipsoid.                                                                          |
|                                                       |                                                                                             | :::                                                                                 |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------+
| ![Public                                              | [GeomHeightPoint1](P_Intergraph_CoordSystems_IProjSpace_GeomHeightPoint1.htm)               | ::: summary                                                                         |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Sets or returns the geometric height of point 1 projection parameter using a double |
|                                                       |                                                                                             | precision value in meters, with positive values increasing towards up. The          |
|                                                       |                                                                                             | parameter is the geometric height of the first of two points used to define the     |
|                                                       |                                                                                             | orientation of the X-axis of the Local Space Rectangular (LSR) projection.          |
|                                                       |                                                                                             | :::                                                                                 |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------+
| ![Public                                              | [GeomHeightPoint2](P_Intergraph_CoordSystems_IProjSpace_GeomHeightPoint2.htm)               | ::: summary                                                                         |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Sets or returns the geometric height of point 2 projection parameter using a double |
|                                                       |                                                                                             | precision value in meters, with positive values increasing towards up. The          |
|                                                       |                                                                                             | parameter is the geometric height of the second of two points used to define the    |
|                                                       |                                                                                             | orientation of the X-axis of the Local Space Rectangular (LSR) projection.          |
|                                                       |                                                                                             | :::                                                                                 |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------+
| ![Public                                              | [HemisphereString](P_Intergraph_CoordSystems_IProjSpace_HemisphereString.htm)               | ::: summary                                                                         |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Sets or returns the projection algorithm\'s hemisphere setting (northern or         |
|                                                       |                                                                                             | southern) using a character string from a standard list.                            |
|                                                       |                                                                                             | :::                                                                                 |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------+
| ![Public                                              | [HemisphereValue](P_Intergraph_CoordSystems_IProjSpace_HemisphereValue.htm)                 | ::: summary                                                                         |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Sets or returns the projection algorithm\'s hemisphere setting (northern or         |
|                                                       |                                                                                             | southern) using a predefined hemisphere constant.                                   |
|                                                       |                                                                                             | :::                                                                                 |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------+
| ![Public                                              | [LatOfOrigin](P_Intergraph_CoordSystems_IProjSpace_LatOfOrigin.htm)                         | ::: summary                                                                         |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Sets or returns the latitude of origin projection parameter using a double          |
|                                                       |                                                                                             | precision value. This property is always in radians with positive values increasing |
|                                                       |                                                                                             | towards north.                                                                      |
|                                                       |                                                                                             | :::                                                                                 |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------+
| ![Public                                              | [LatOfTrueScale](P_Intergraph_CoordSystems_IProjSpace_LatOfTrueScale.htm)                   | ::: summary                                                                         |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Sets or returns the latitude of true scale projection parameter using a double      |
|                                                       |                                                                                             | precision value. This property is always in radians with positive values increasing |
|                                                       |                                                                                             | towards north.                                                                      |
|                                                       |                                                                                             | :::                                                                                 |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------+
| ![Public                                              | [LatPoint1](P_Intergraph_CoordSystems_IProjSpace_LatPoint1.htm)                             | ::: summary                                                                         |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Sets or returns the latitude of point 1 projection parameter using a double         |
|                                                       |                                                                                             | precision value. This property is always in radians with positive values increasing |
|                                                       |                                                                                             | towards north.                                                                      |
|                                                       |                                                                                             | :::                                                                                 |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------+
| ![Public                                              | [LatPoint2](P_Intergraph_CoordSystems_IProjSpace_LatPoint2.htm)                             | ::: summary                                                                         |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Sets or returns the latitude of point 2 projection parameter using a double         |
|                                                       |                                                                                             | precision value. This property is always in radians with positive values increasing |
|                                                       |                                                                                             | towards north.                                                                      |
|                                                       |                                                                                             | :::                                                                                 |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------+
| ![Public                                              | [LonOfOrigin](P_Intergraph_CoordSystems_IProjSpace_LonOfOrigin.htm)                         | ::: summary                                                                         |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Sets or returns the longitude of origin projection parameter using a double         |
|                                                       |                                                                                             | precision value. This property is always in radians with positive values increasing |
|                                                       |                                                                                             | towards east.                                                                       |
|                                                       |                                                                                             | :::                                                                                 |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------+
| ![Public                                              | [LonPoint1](P_Intergraph_CoordSystems_IProjSpace_LonPoint1.htm)                             | ::: summary                                                                         |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Sets or returns the longitude of point 1 projection parameter using a double        |
|                                                       |                                                                                             | precision value. This property is always in radians with positive values increasing |
|                                                       |                                                                                             | towards east.                                                                       |
|                                                       |                                                                                             | :::                                                                                 |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------+
| ![Public                                              | [LonPoint2](P_Intergraph_CoordSystems_IProjSpace_LonPoint2.htm)                             | ::: summary                                                                         |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Sets or returns the longitude of point 2 projection parameter using a double        |
|                                                       |                                                                                             | precision value. This property is always in radians with positive values increasing |
|                                                       |                                                                                             | towards east.                                                                       |
|                                                       |                                                                                             | :::                                                                                 |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------+
| ![Public                                              | [ProjAlgorithmString](P_Intergraph_CoordSystems_IProjSpace_ProjAlgorithmString.htm)         | ::: summary                                                                         |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Sets or returns the projection algorithm using a character string from a standard   |
|                                                       |                                                                                             | list of projection algorithm string names. The projection algorithm may be used by  |
|                                                       |                                                                                             | other interface implementations to transform coordinates between the geographic and |
|                                                       |                                                                                             | projected reference spaces.                                                         |
|                                                       |                                                                                             | :::                                                                                 |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------+
| ![Public                                              | [ProjAlgorithmStrings](P_Intergraph_CoordSystems_IProjSpace_ProjAlgorithmStrings.htm)       | ::: summary                                                                         |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Returns a string collection that enumerates the list of names of the available      |
|                                                       |                                                                                             | projection algorithms. This enumeration is the set of possible values for the       |
|                                                       |                                                                                             | [ProjAlgorithmString](P_Intergraph_CoordSystems_IProjSpace_ProjAlgorithmString.htm) |
|                                                       |                                                                                             | property.                                                                           |
|                                                       |                                                                                             | :::                                                                                 |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------+
| ![Public                                              | [ProjAlgorithmValue](P_Intergraph_CoordSystems_IProjSpace_ProjAlgorithmValue.htm)           | ::: summary                                                                         |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Sets or returns the projection algorithm using a predefined projection algorithm    |
|                                                       |                                                                                             | constant. The projection algorithm may be used by other interface implementations   |
|                                                       |                                                                                             | to transform coordinates between the geographic and projected reference spaces.     |
|                                                       |                                                                                             | :::                                                                                 |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------+
| ![Public                                              | [ScaleReductFactorString](P_Intergraph_CoordSystems_IProjSpace_ScaleReductFactorString.htm) | ::: summary                                                                         |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Sets or returns the scale reduction factor projection parameter using a formatted   |
|                                                       |                                                                                             | numeric string. This property is a unitless, positive, non-zero numeric string.     |
|                                                       |                                                                                             | :::                                                                                 |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------+
| ![Public                                              | [ScaleReductFactorValue](P_Intergraph_CoordSystems_IProjSpace_ScaleReductFactorValue.htm)   | ::: summary                                                                         |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Sets or returns the scale reduction factor projection parameter using a double      |
|                                                       |                                                                                             | precision value. This property is a unitless, positive, non-zero value.             |
|                                                       |                                                                                             | :::                                                                                 |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------+
| ![Public                                              | [StandPar1](P_Intergraph_CoordSystems_IProjSpace_StandPar1.htm)                             | ::: summary                                                                         |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Sets or returns the first standard parallel projection parameter value using a      |
|                                                       |                                                                                             | double precision value in radians, where positive values increase towards north.    |
|                                                       |                                                                                             | :::                                                                                 |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------+
| ![Public                                              | [StandPar2](P_Intergraph_CoordSystems_IProjSpace_StandPar2.htm)                             | ::: summary                                                                         |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Sets or returns the second standard parallel projection parameter value using a     |
|                                                       |                                                                                             | double precision value in radians, where positive values increase towards north.    |
|                                                       |                                                                                             | :::                                                                                 |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------+
| ![Public                                              | [ZoneString](P_Intergraph_CoordSystems_IProjSpace_ZoneString.htm)                           | ::: summary                                                                         |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Sets or returns the zone projection parameter using a formatted string.             |
|                                                       |                                                                                             | :::                                                                                 |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------+
| ![Public                                              | [ZoneValue](P_Intergraph_CoordSystems_IProjSpace_ZoneValue.htm)                             | ::: summary                                                                         |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Sets or returns the zone projection parameter using a unitless integer value.       |
|                                                       |                                                                                             | :::                                                                                 |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------+

[Top](#PageHeader)
:::

::: {#seeAlsoSection .collapsibleAreaRegion}
[![](../icons/SectionExpanded.png){#ID1RBToggle .collapseToggle}See
Also]{.collapsibleRegionTitle onclick="SectionExpandCollapse('ID1RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID1RB', event)"
tabindex="0"}
:::

::::: {#ID1RBSection .collapsibleSection}
#### Reference {#reference .subHeading}

::: seeAlsoStyle
[IProjSpace Interface](T_Intergraph_CoordSystems_IProjSpace.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::
:::::
:::::::::
::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
