::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::: pageBody
::::::::: {#TopicContent .topicContent}
+-----------------------------------------------------------------------+
| # IGeogSpace Properties                                               |
+-----------------------------------------------------------------------+

[]{.introStyle}

The [IGeogSpace](T_Intergraph_CoordSystems_IGeogSpace.htm) type exposes
the following members.

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID0RBToggle
.collapseToggle}Properties]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID0RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID0RB', event)"
tabindex="0"}
:::

::: {#ID0RBSection .collapsibleSection}
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+------------------------------------------------------------+
|                                                       | Name                                                                                        | Description                                                |
+=======================================================+=============================================================================================+============================================================+
| ![Public                                              | [EccentricityString](P_Intergraph_CoordSystems_IGeogSpace_EccentricityString.htm)           | ::: summary                                                |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Sets or returns the eccentricity of the reference          |
|                                                       |                                                                                             | ellipsoid using a formatted string. The eccentricity of    |
|                                                       |                                                                                             | the reference ellipsoid is a unitless parameter.           |
|                                                       |                                                                                             | :::                                                        |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+------------------------------------------------------------+
| ![Public                                              | [EccentricityValue](P_Intergraph_CoordSystems_IGeogSpace_EccentricityValue.htm)             | ::: summary                                                |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Sets or returns the eccentricity of the reference          |
|                                                       |                                                                                             | ellipsoid using a double precision value. The eccentricity |
|                                                       |                                                                                             | of the reference ellipsoid is a unitless parameter.        |
|                                                       |                                                                                             | :::                                                        |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+------------------------------------------------------------+
| ![Public                                              | [EllipsoidString](P_Intergraph_CoordSystems_IGeogSpace_EllipsoidString.htm)                 | ::: summary                                                |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Sets or returns the reference ellipsoid using a character  |
|                                                       |                                                                                             | string from a standard list of ellipsoid character string  |
|                                                       |                                                                                             | names.                                                     |
|                                                       |                                                                                             | :::                                                        |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+------------------------------------------------------------+
| ![Public                                              | [EllipsoidStrings](P_Intergraph_CoordSystems_IGeogSpace_EllipsoidStrings.htm)               | ::: summary                                                |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Returns a collection that enumerates the list of available |
|                                                       |                                                                                             | ellipsoid names.                                           |
|                                                       |                                                                                             | :::                                                        |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+------------------------------------------------------------+
| ![Public                                              | [EllipsoidValue](P_Intergraph_CoordSystems_IGeogSpace_EllipsoidValue.htm)                   | ::: summary                                                |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Sets or returns the reference ellipsoid using a predefined |
|                                                       |                                                                                             | ellipsoid constant.                                        |
|                                                       |                                                                                             | :::                                                        |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+------------------------------------------------------------+
| ![Public                                              | [EquatorialRadius](P_Intergraph_CoordSystems_IGeogSpace_EquatorialRadius.htm)               | ::: summary                                                |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Sets or returns the equatorial radius of the reference     |
|                                                       |                                                                                             | ellipsoid using a double precision value in meters.        |
|                                                       |                                                                                             | :::                                                        |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+------------------------------------------------------------+
| ![Public                                              | [FlatteningInverseString](P_Intergraph_CoordSystems_IGeogSpace_FlatteningInverseString.htm) | ::: summary                                                |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Sets or returns the flattening inverse of the reference    |
|                                                       |                                                                                             | ellipsoid using a formatted string. The flattening inverse |
|                                                       |                                                                                             | of the reference ellipsoid is a unitless parameter.        |
|                                                       |                                                                                             | :::                                                        |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+------------------------------------------------------------+
| ![Public                                              | [FlatteningInverseValue](P_Intergraph_CoordSystems_IGeogSpace_FlatteningInverseValue.htm)   | ::: summary                                                |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Sets or returns the flattening inverse of the reference    |
|                                                       |                                                                                             | ellipsoid using a double precision value. The flattening   |
|                                                       |                                                                                             | inverse of the reference ellipsoid is a unitless           |
|                                                       |                                                                                             | parameter.                                                 |
|                                                       |                                                                                             | :::                                                        |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+------------------------------------------------------------+
| ![Public                                              | [FlatteningString](P_Intergraph_CoordSystems_IGeogSpace_FlatteningString.htm)               | ::: summary                                                |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Sets or returns the flattening of the reference ellipsoid  |
|                                                       |                                                                                             | using a formatted string. The flattening of the reference  |
|                                                       |                                                                                             | ellipsoid is a unitless parameter.                         |
|                                                       |                                                                                             | :::                                                        |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+------------------------------------------------------------+
| ![Public                                              | [FlatteningValue](P_Intergraph_CoordSystems_IGeogSpace_FlatteningValue.htm)                 | ::: summary                                                |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Sets or returns the flattening of the reference ellipsoid  |
|                                                       |                                                                                             | using a double precision value. The flattening of the      |
|                                                       |                                                                                             | reference ellipsoid is a unitless parameter.               |
|                                                       |                                                                                             | :::                                                        |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+------------------------------------------------------------+
| ![Public                                              | [GeodeticDatumString](P_Intergraph_CoordSystems_IGeogSpace_GeodeticDatumString.htm)         | ::: summary                                                |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Sets or returns the horizontal geodetic datum referenced   |
|                                                       |                                                                                             | by all of the reference spaces of the owning               |
|                                                       |                                                                                             | [IRefSpaceMgr](T_Intergraph_CoordSystems_IRefSpaceMgr.htm) |
|                                                       |                                                                                             | interface using a character string from a list of standard |
|                                                       |                                                                                             | (predefined) or named (configurable) geodetic datum        |
|                                                       |                                                                                             | character string names.                                    |
|                                                       |                                                                                             | :::                                                        |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+------------------------------------------------------------+
| ![Public                                              | [GeodeticDatumStrings](P_Intergraph_CoordSystems_IGeogSpace_GeodeticDatumStrings.htm)       | ::: summary                                                |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Returns a collection that enumerates the list of available |
|                                                       |                                                                                             | geodetic datum names.                                      |
|                                                       |                                                                                             | :::                                                        |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+------------------------------------------------------------+
| ![Public                                              | [GeodeticDatumValue](P_Intergraph_CoordSystems_IGeogSpace_GeodeticDatumValue.htm)           | ::: summary                                                |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Sets or returns the horizontal geodetic datum referenced   |
|                                                       |                                                                                             | by all of the reference spaces of the owning               |
|                                                       |                                                                                             | [IRefSpaceMgr](T_Intergraph_CoordSystems_IRefSpaceMgr.htm) |
|                                                       |                                                                                             | interface using a constant value from an enumeration.      |
|                                                       |                                                                                             | :::                                                        |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+------------------------------------------------------------+
| ![Public                                              | [PolarRadius](P_Intergraph_CoordSystems_IGeogSpace_PolarRadius.htm)                         | ::: summary                                                |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Sets or returns the polar radius of the reference          |
|                                                       |                                                                                             | ellipsoid using a double precision value in meters.        |
|                                                       |                                                                                             | :::                                                        |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+------------------------------------------------------------+
| ![Public                                              | [VerticalDatumString](P_Intergraph_CoordSystems_IGeogSpace_VerticalDatumString.htm)         | ::: summary                                                |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Sets or returns the vertical datum referenced by all of    |
|                                                       |                                                                                             | the reference spaces of the associated                     |
|                                                       |                                                                                             | [IRefSpaceMgr](T_Intergraph_CoordSystems_IRefSpaceMgr.htm) |
|                                                       |                                                                                             | interface using a character string from a list of standard |
|                                                       |                                                                                             | (predefined) vertical datum character string names.        |
|                                                       |                                                                                             | :::                                                        |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+------------------------------------------------------------+
| ![Public                                              | [VerticalDatumStrings](P_Intergraph_CoordSystems_IGeogSpace_VerticalDatumStrings.htm)       | ::: summary                                                |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Returns a collection that enumerates the list of available |
|                                                       |                                                                                             | vertical datum names.                                      |
|                                                       |                                                                                             | :::                                                        |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+------------------------------------------------------------+
| ![Public                                              | [VerticalDatumValue](P_Intergraph_CoordSystems_IGeogSpace_VerticalDatumValue.htm)           | ::: summary                                                |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Sets or returns the vertical datum referenced by all of    |
|                                                       |                                                                                             | the reference spaces of the associated                     |
|                                                       |                                                                                             | [IRefSpaceMgr](T_Intergraph_CoordSystems_IRefSpaceMgr.htm) |
|                                                       |                                                                                             | interface using a constant value from an enumeration.      |
|                                                       |                                                                                             | :::                                                        |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+------------------------------------------------------------+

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
[IGeogSpace Interface](T_Intergraph_CoordSystems_IGeogSpace.htm)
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
