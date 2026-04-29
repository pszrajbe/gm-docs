::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::: pageBody
::::::::: {#TopicContent .topicContent}
+-----------------------------------------------------------------------+
| # IStandardMolodensky Properties                                      |
+-----------------------------------------------------------------------+

[]{.introStyle}

The
[IStandardMolodensky](T_Intergraph_CoordSystems_IStandardMolodensky.htm)
type exposes the following members.

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID0RBToggle
.collapseToggle}Properties]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID0RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID0RB', event)"
tabindex="0"}
:::

::: {#ID0RBSection .collapsibleSection}
+-------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------+-----------------------+
|                                                       | Name                                                                                                                     | Description           |
+=======================================================+==========================================================================================================================+=======================+
| ![Public                                              | [DeltaEquatorialRadius](P_Intergraph_CoordSystems_IStandardMolodensky_DeltaEquatorialRadius.htm)                         | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                          | Sets or returns the   |
|                                                       |                                                                                                                          | difference between    |
|                                                       |                                                                                                                          | the equatorial radius |
|                                                       |                                                                                                                          | of the forward output |
|                                                       |                                                                                                                          | reference ellipsoid   |
|                                                       |                                                                                                                          | and the equatorial    |
|                                                       |                                                                                                                          | radius of the forward |
|                                                       |                                                                                                                          | input reference       |
|                                                       |                                                                                                                          | ellipsoid for the     |
|                                                       |                                                                                                                          | Standard Molodensky   |
|                                                       |                                                                                                                          | transformation.       |
|                                                       |                                                                                                                          | :::                   |
+-------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [DeltaFlattening](P_Intergraph_CoordSystems_IStandardMolodensky_DeltaFlattening.htm)                                     | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                          | Sets or returns the   |
|                                                       |                                                                                                                          | difference between    |
|                                                       |                                                                                                                          | the flattening of the |
|                                                       |                                                                                                                          | forward output        |
|                                                       |                                                                                                                          | reference ellipsoid   |
|                                                       |                                                                                                                          | and the flattening of |
|                                                       |                                                                                                                          | the forward input     |
|                                                       |                                                                                                                          | reference ellipsoid   |
|                                                       |                                                                                                                          | for the Standard      |
|                                                       |                                                                                                                          | Molodensky            |
|                                                       |                                                                                                                          | transformation.       |
|                                                       |                                                                                                                          | :::                   |
+-------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [DeltaX](P_Intergraph_CoordSystems_IStandardMolodensky_DeltaX.htm)                                                       | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                          | Sets or returns the   |
|                                                       |                                                                                                                          | geocentric X shift    |
|                                                       |                                                                                                                          | between the centers   |
|                                                       |                                                                                                                          | of the forward input  |
|                                                       |                                                                                                                          | reference ellipsoid   |
|                                                       |                                                                                                                          | and the forward       |
|                                                       |                                                                                                                          | output reference      |
|                                                       |                                                                                                                          | ellipsoid for the     |
|                                                       |                                                                                                                          | Standard Molodensky   |
|                                                       |                                                                                                                          | transformation.       |
|                                                       |                                                                                                                          | :::                   |
+-------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [DeltaY](P_Intergraph_CoordSystems_IStandardMolodensky_DeltaY.htm)                                                       | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                          | Sets or returns the   |
|                                                       |                                                                                                                          | geocentric Y shift    |
|                                                       |                                                                                                                          | between the centers   |
|                                                       |                                                                                                                          | of the forward input  |
|                                                       |                                                                                                                          | reference ellipsoid   |
|                                                       |                                                                                                                          | and the forward       |
|                                                       |                                                                                                                          | output reference      |
|                                                       |                                                                                                                          | ellipsoid for the     |
|                                                       |                                                                                                                          | Standard Molodensky   |
|                                                       |                                                                                                                          | transformation.       |
|                                                       |                                                                                                                          | :::                   |
+-------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [DeltaZ](P_Intergraph_CoordSystems_IStandardMolodensky_DeltaZ.htm)                                                       | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                          | Sets or returns the   |
|                                                       |                                                                                                                          | geocentric Z shift    |
|                                                       |                                                                                                                          | between the centers   |
|                                                       |                                                                                                                          | of the forward input  |
|                                                       |                                                                                                                          | reference ellipsoid   |
|                                                       |                                                                                                                          | and the forward       |
|                                                       |                                                                                                                          | output reference      |
|                                                       |                                                                                                                          | ellipsoid for the     |
|                                                       |                                                                                                                          | Standard Molodensky   |
|                                                       |                                                                                                                          | transformation.       |
|                                                       |                                                                                                                          | :::                   |
+-------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [EllipsoidStrings](P_Intergraph_CoordSystems_IStandardMolodensky_EllipsoidStrings.htm)                                   | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                          | Returns a collection  |
|                                                       |                                                                                                                          | that enumerates the   |
|                                                       |                                                                                                                          | list of available     |
|                                                       |                                                                                                                          | ellipsoid names.      |
|                                                       |                                                                                                                          | :::                   |
+-------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [ForwardInputSpaceEccentricity](P_Intergraph_CoordSystems_IStandardMolodensky_ForwardInputSpaceEccentricity.htm)         | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                          | Sets or returns the   |
|                                                       |                                                                                                                          | eccentricity for the  |
|                                                       |                                                                                                                          | forward input space   |
|                                                       |                                                                                                                          | reference ellipsoid   |
|                                                       |                                                                                                                          | for the Standard      |
|                                                       |                                                                                                                          | Molodensky            |
|                                                       |                                                                                                                          | transformation. This  |
|                                                       |                                                                                                                          | property is unitless. |
|                                                       |                                                                                                                          | :::                   |
+-------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [ForwardInputSpaceEllipsoidString](P_Intergraph_CoordSystems_IStandardMolodensky_ForwardInputSpaceEllipsoidString.htm)   | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                          | Sets or returns the   |
|                                                       |                                                                                                                          | Standard Molodensky   |
|                                                       |                                                                                                                          | transformation\'s     |
|                                                       |                                                                                                                          | forward input space   |
|                                                       |                                                                                                                          | reference ellipsoid   |
|                                                       |                                                                                                                          | using a character     |
|                                                       |                                                                                                                          | string from a         |
|                                                       |                                                                                                                          | standard list of      |
|                                                       |                                                                                                                          | ellipsoid character   |
|                                                       |                                                                                                                          | string names.         |
|                                                       |                                                                                                                          | :::                   |
+-------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [ForwardInputSpaceEllipsoidValue](P_Intergraph_CoordSystems_IStandardMolodensky_ForwardInputSpaceEllipsoidValue.htm)     | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                          | Sets or returns the   |
|                                                       |                                                                                                                          | Standard Molodensky   |
|                                                       |                                                                                                                          | transformation\'s     |
|                                                       |                                                                                                                          | forward input space   |
|                                                       |                                                                                                                          | reference ellipsoid   |
|                                                       |                                                                                                                          | using a predefined    |
|                                                       |                                                                                                                          | ellipsoid constant.   |
|                                                       |                                                                                                                          | :::                   |
+-------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [ForwardInputSpaceEquatorialRadius](P_Intergraph_CoordSystems_IStandardMolodensky_ForwardInputSpaceEquatorialRadius.htm) | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                          | Sets or returns the   |
|                                                       |                                                                                                                          | equatorial radius for |
|                                                       |                                                                                                                          | the forward input     |
|                                                       |                                                                                                                          | space reference       |
|                                                       |                                                                                                                          | ellipsoid for the     |
|                                                       |                                                                                                                          | Standard Molodensky   |
|                                                       |                                                                                                                          | transformation. This  |
|                                                       |                                                                                                                          | property is always in |
|                                                       |                                                                                                                          | meters.               |
|                                                       |                                                                                                                          | :::                   |
+-------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------+-----------------------+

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
[IStandardMolodensky
Interface](T_Intergraph_CoordSystems_IStandardMolodensky.htm)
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
