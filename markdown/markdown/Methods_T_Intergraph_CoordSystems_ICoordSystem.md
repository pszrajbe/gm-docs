::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::: pageBody
::::::::: {#TopicContent .topicContent}
+-----------------------------------------------------------------------+
| # ICoordSystem Methods                                                |
+-----------------------------------------------------------------------+

[]{.introStyle}

The [ICoordSystem](T_Intergraph_CoordSystems_ICoordSystem.htm) type
exposes the following members.

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID0RBToggle
.collapseToggle}Methods]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID0RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID0RB', event)"
tabindex="0"}
:::

::: {#ID0RBSection .collapsibleSection}
+-------------------------------------------------+---------------------------------------------------------------------------------------------------------------------------+---------------------------------------------------------+
|                                                 | Name                                                                                                                      | Description                                             |
+=================================================+===========================================================================================================================+=========================================================+
| ![Public                                        | [ChangeGUID](M_Intergraph_CoordSystems_ICoordSystem_ChangeGUID.htm)                                                       | ::: summary                                             |
| method](../icons/pubmethod.gif "Public method") |                                                                                                                           | Assigns a new unique identifier to the coordinate       |
|                                                 |                                                                                                                           | system. The identifier is automatically generated and   |
|                                                 |                                                                                                                           | can be returned with the                                |
|                                                 |                                                                                                                           | [GUID](P_Intergraph_CoordSystems_ICoordSystem_GUID.htm) |
|                                                 |                                                                                                                           | property.                                               |
|                                                 |                                                                                                                           | :::                                                     |
+-------------------------------------------------+---------------------------------------------------------------------------------------------------------------------------+---------------------------------------------------------+
| ![Public                                        | [FormatGCoordSystemTableRow](M_Intergraph_CoordSystems_ICoordSystem_FormatGCoordSystemTableRow.htm)                       | ::: summary                                             |
| method](../icons/pubmethod.gif "Public method") |                                                                                                                           | Saves the coordinate system definition into an array of |
|                                                 |                                                                                                                           | objects representing a row in an Intergraph Geographic  |
|                                                 |                                                                                                                           | Data Objects (GDO) coordinate system table.             |
|                                                 |                                                                                                                           | :::                                                     |
+-------------------------------------------------+---------------------------------------------------------------------------------------------------------------------------+---------------------------------------------------------+
| ![Public                                        | [GetApprox3DimDataCenterAsGeocPntVal](M_Intergraph_CoordSystems_ICoordSystem_GetApprox3DimDataCenterAsGeocPntVal.htm)     | ::: summary                                             |
| method](../icons/pubmethod.gif "Public method") |                                                                                                                           | Returns the approximate 3-D data center as a geocentric |
|                                                 |                                                                                                                           | point. This point is returned as double values for the  |
|                                                 |                                                                                                                           | X, Y, and Z geocentric coordinates.                     |
|                                                 |                                                                                                                           | :::                                                     |
+-------------------------------------------------+---------------------------------------------------------------------------------------------------------------------------+---------------------------------------------------------+
| ![Public                                        | [GetApproxHorizDataCenterAsGeogPntVal](M_Intergraph_CoordSystems_ICoordSystem_GetApproxHorizDataCenterAsGeogPntVal.htm)   | ::: summary                                             |
| method](../icons/pubmethod.gif "Public method") |                                                                                                                           | Returns the approximate horizontal data center as a     |
|                                                 |                                                                                                                           | geographic point. This point is returned as double      |
|                                                 |                                                                                                                           | values for the geographic point\'s longitude and        |
|                                                 |                                                                                                                           | latitude.                                               |
|                                                 |                                                                                                                           | :::                                                     |
+-------------------------------------------------+---------------------------------------------------------------------------------------------------------------------------+---------------------------------------------------------+
| ![Public                                        | [GetApproxHorizDataCenterAsPaperPntVal](M_Intergraph_CoordSystems_ICoordSystem_GetApproxHorizDataCenterAsPaperPntVal.htm) | ::: summary                                             |
| method](../icons/pubmethod.gif "Public method") |                                                                                                                           | Returns the approximate horizontal data center as a     |
|                                                 |                                                                                                                           | paper point. This point is returned as double values    |
|                                                 |                                                                                                                           | for the paper point\'s X and Y coordinates.             |
|                                                 |                                                                                                                           | :::                                                     |
+-------------------------------------------------+---------------------------------------------------------------------------------------------------------------------------+---------------------------------------------------------+
| ![Public                                        | [GetApproxHorizDataCenterAsProjPntVal](M_Intergraph_CoordSystems_ICoordSystem_GetApproxHorizDataCenterAsProjPntVal.htm)   | ::: summary                                             |
| method](../icons/pubmethod.gif "Public method") |                                                                                                                           | Returns the approximate horizontal data center as a     |
|                                                 |                                                                                                                           | projection point. This point is returned as double      |
|                                                 |                                                                                                                           | values for the projection point\'s X and Y coordinates. |
|                                                 |                                                                                                                           | :::                                                     |
+-------------------------------------------------+---------------------------------------------------------------------------------------------------------------------------+---------------------------------------------------------+
| ![Public                                        | [GetHorizResByAngAlongGroundVal](M_Intergraph_CoordSystems_ICoordSystem_GetHorizResByAngAlongGroundVal.htm)               | ::: summary                                             |
| method](../icons/pubmethod.gif "Public method") |                                                                                                                           | Returns the horizontal storage resolution as an angle   |
|                                                 |                                                                                                                           | along the surface of the unscaled ellipsoidal model of  |
|                                                 |                                                                                                                           | the Earth (\"Ground\").                                 |
|                                                 |                                                                                                                           | :::                                                     |
+-------------------------------------------------+---------------------------------------------------------------------------------------------------------------------------+---------------------------------------------------------+
| ![Public                                        | [GetHorizResByGroundDistVal](M_Intergraph_CoordSystems_ICoordSystem_GetHorizResByGroundDistVal.htm)                       | ::: summary                                             |
| method](../icons/pubmethod.gif "Public method") |                                                                                                                           | Returns the horizontal storage resolution as a distance |
|                                                 |                                                                                                                           | on the unscaled projection plane that models the        |
|                                                 |                                                                                                                           | surface of the Earth (\"Ground distance\").             |
|                                                 |                                                                                                                           | :::                                                     |
+-------------------------------------------------+---------------------------------------------------------------------------------------------------------------------------+---------------------------------------------------------+
| ![Public                                        | [GetHorizResByPaperDistVal](M_Intergraph_CoordSystems_ICoordSystem_GetHorizResByPaperDistVal.htm)                         | ::: summary                                             |
| method](../icons/pubmethod.gif "Public method") |                                                                                                                           | Returns the horizontal storage resolution in reference  |
|                                                 |                                                                                                                           | to a distance on the paper plane scaled from the        |
|                                                 |                                                                                                                           | projection plane which models the surface of the Earth. |
|                                                 |                                                                                                                           | :::                                                     |
+-------------------------------------------------+---------------------------------------------------------------------------------------------------------------------------+---------------------------------------------------------+
| ![Public                                        | [GetStorageMeridianConvergence](M_Intergraph_CoordSystems_ICoordSystem_GetStorageMeridianConvergence.htm)                 | ::: summary                                             |
| method](../icons/pubmethod.gif "Public method") |                                                                                                                           | Returns the meridian convergence of the storage         |
|                                                 |                                                                                                                           | reference space at a specified geographic point. This   |
|                                                 |                                                                                                                           | meridian convergence is the angle from the positive Y   |
|                                                 |                                                                                                                           | storage space axis to geographic North.                 |
|                                                 |                                                                                                                           | :::                                                     |
+-------------------------------------------------+---------------------------------------------------------------------------------------------------------------------------+---------------------------------------------------------+
| ![Public                                        | [GetVertResByHeightVal](M_Intergraph_CoordSystems_ICoordSystem_GetVertResByHeightVal.htm)                                 | ::: summary                                             |
| method](../icons/pubmethod.gif "Public method") |                                                                                                                           | Returns the vertical storage resolution in reference to |
|                                                 |                                                                                                                           | a height above the surface of the Earth.                |
|                                                 |                                                                                                                           | :::                                                     |
+-------------------------------------------------+---------------------------------------------------------------------------------------------------------------------------+---------------------------------------------------------+
| ![Public                                        | [GetVertResByPaperHeightVal](M_Intergraph_CoordSystems_ICoordSystem_GetVertResByPaperHeightVal.htm)                       | ::: summary                                             |
| method](../icons/pubmethod.gif "Public method") |                                                                                                                           | Returns the vertical storage resolution in reference to |
|                                                 |                                                                                                                           | a height above the paper plane scaled from the          |
|                                                 |                                                                                                                           | projection plane which models the surface of the Earth. |
|                                                 |                                                                                                                           | :::                                                     |
+-------------------------------------------------+---------------------------------------------------------------------------------------------------------------------------+---------------------------------------------------------+
| ![Public                                        | [IsEssentiallyIdentical](M_Intergraph_CoordSystems_ICoordSystem_IsEssentiallyIdentical.htm)                               | ::: summary                                             |
| method](../icons/pubmethod.gif "Public method") |                                                                                                                           | Returns [true]{.code} if storage coordinates based on   |
|                                                 |                                                                                                                           | the given coordinate system and this coordinate system  |
|                                                 |                                                                                                                           | would reference the same location.                      |
|                                                 |                                                                                                                           | :::                                                     |
+-------------------------------------------------+---------------------------------------------------------------------------------------------------------------------------+---------------------------------------------------------+
| ![Public                                        | [LoadFromFile](M_Intergraph_CoordSystems_ICoordSystem_LoadFromFile.htm)                                                   | ::: summary                                             |
| method](../icons/pubmethod.gif "Public method") |                                                                                                                           | Loads the coordinate system definition from a file.     |
|                                                 |                                                                                                                           | :::                                                     |
+-------------------------------------------------+---------------------------------------------------------------------------------------------------------------------------+---------------------------------------------------------+
| ![Public                                        | [LoadFromGCoordSystemTableRowFormat](M_Intergraph_CoordSystems_ICoordSystem_LoadFromGCoordSystemTableRowFormat.htm)       | ::: summary                                             |
| method](../icons/pubmethod.gif "Public method") |                                                                                                                           | Loads the coordinate system definition from an array of |
|                                                 |                                                                                                                           | objects representing a row in an Intergraph Geographic  |
|                                                 |                                                                                                                           | Data Objects (GDO) coordinate system table. The         |
|                                                 |                                                                                                                           | retrieved data overwrites the current definition of the |
|                                                 |                                                                                                                           | coordinate system.                                      |
|                                                 |                                                                                                                           | :::                                                     |
+-------------------------------------------------+---------------------------------------------------------------------------------------------------------------------------+---------------------------------------------------------+
| ![Public                                        | [LoadFromMGEFileSecondaryCoordSystem](M_Intergraph_CoordSystems_ICoordSystem_LoadFromMGEFileSecondaryCoordSystem.htm)     | ::: summary                                             |
| method](../icons/pubmethod.gif "Public method") |                                                                                                                           | Loads the coordinate system definition from a Modular   |
|                                                 |                                                                                                                           | GIS Environment (MGE) design file using the secondary   |
|                                                 |                                                                                                                           | coordinate system of the MGE file.                      |
|                                                 |                                                                                                                           | :::                                                     |
+-------------------------------------------------+---------------------------------------------------------------------------------------------------------------------------+---------------------------------------------------------+
| ![Public                                        | [SaveToFile](M_Intergraph_CoordSystems_ICoordSystem_SaveToFile.htm)                                                       | ::: summary                                             |
| method](../icons/pubmethod.gif "Public method") |                                                                                                                           | Writes the coordinate system definition to an OLE       |
|                                                 |                                                                                                                           | Structured Storage file.                                |
|                                                 |                                                                                                                           | :::                                                     |
+-------------------------------------------------+---------------------------------------------------------------------------------------------------------------------------+---------------------------------------------------------+
| ![Public                                        | [SetApprox3DimDataCenterAsGeocPntVal](M_Intergraph_CoordSystems_ICoordSystem_SetApprox3DimDataCenterAsGeocPntVal.htm)     | ::: summary                                             |
| method](../icons/pubmethod.gif "Public method") |                                                                                                                           | Sets the approximate 3D data center using a geocentric  |
|                                                 |                                                                                                                           | point. This method requires values for the geocentric   |
|                                                 |                                                                                                                           | point\'s X, Y, and Z coordinates as inputs.             |
|                                                 |                                                                                                                           | :::                                                     |
+-------------------------------------------------+---------------------------------------------------------------------------------------------------------------------------+---------------------------------------------------------+
| ![Public                                        | [SetApproxHorizDataCenterAsGeogPntVal](M_Intergraph_CoordSystems_ICoordSystem_SetApproxHorizDataCenterAsGeogPntVal.htm)   | ::: summary                                             |
| method](../icons/pubmethod.gif "Public method") |                                                                                                                           | Sets the approximate horizontal data center using a     |
|                                                 |                                                                                                                           | geographic point. This method requires values for the   |
|                                                 |                                                                                                                           | geographic point\'s longitude and latitude as inputs.   |
|                                                 |                                                                                                                           | :::                                                     |
+-------------------------------------------------+---------------------------------------------------------------------------------------------------------------------------+---------------------------------------------------------+
| ![Public                                        | [SetApproxHorizDataCenterAsPaperPntVal](M_Intergraph_CoordSystems_ICoordSystem_SetApproxHorizDataCenterAsPaperPntVal.htm) | ::: summary                                             |
| method](../icons/pubmethod.gif "Public method") |                                                                                                                           | Sets the approximate horizontal data center using a     |
|                                                 |                                                                                                                           | paper point. This method requires values for the paper  |
|                                                 |                                                                                                                           | point\'s X and Y coordinates as inputs.                 |
|                                                 |                                                                                                                           | :::                                                     |
+-------------------------------------------------+---------------------------------------------------------------------------------------------------------------------------+---------------------------------------------------------+
| ![Public                                        | [SetApproxHorizDataCenterAsProjPntVal](M_Intergraph_CoordSystems_ICoordSystem_SetApproxHorizDataCenterAsProjPntVal.htm)   | ::: summary                                             |
| method](../icons/pubmethod.gif "Public method") |                                                                                                                           | Sets the approximate horizontal data center using a     |
|                                                 |                                                                                                                           | projection point. This method requires values for the   |
|                                                 |                                                                                                                           | projection point\'s X and Y coordinates as inputs.      |
|                                                 |                                                                                                                           | :::                                                     |
+-------------------------------------------------+---------------------------------------------------------------------------------------------------------------------------+---------------------------------------------------------+
| ![Public                                        | [SetHorizResByAngAlongGroundVal](M_Intergraph_CoordSystems_ICoordSystem_SetHorizResByAngAlongGroundVal.htm)               | ::: summary                                             |
| method](../icons/pubmethod.gif "Public method") |                                                                                                                           | Sets the horizontal storage resolution as an angle      |
|                                                 |                                                                                                                           | along the surface of the unscaled ellipsoidal model of  |
|                                                 |                                                                                                                           | the Earth (\"Ground\").                                 |
|                                                 |                                                                                                                           | :::                                                     |
+-------------------------------------------------+---------------------------------------------------------------------------------------------------------------------------+---------------------------------------------------------+
| ![Public                                        | [SetHorizResByGroundDistVal](M_Intergraph_CoordSystems_ICoordSystem_SetHorizResByGroundDistVal.htm)                       | ::: summary                                             |
| method](../icons/pubmethod.gif "Public method") |                                                                                                                           | Sets the horizontal storage resolution as a distance on |
|                                                 |                                                                                                                           | the unscaled projection plane that models the surface   |
|                                                 |                                                                                                                           | of the Earth (\"Ground distance\").                     |
|                                                 |                                                                                                                           | :::                                                     |
+-------------------------------------------------+---------------------------------------------------------------------------------------------------------------------------+---------------------------------------------------------+
| ![Public                                        | [SetHorizResByPaperDistVal](M_Intergraph_CoordSystems_ICoordSystem_SetHorizResByPaperDistVal.htm)                         | ::: summary                                             |
| method](../icons/pubmethod.gif "Public method") |                                                                                                                           | Sets the horizontal storage resolution as a distance on |
|                                                 |                                                                                                                           | the paper plane scaled from the projection plane which  |
|                                                 |                                                                                                                           | models the surface of the Earth.                        |
|                                                 |                                                                                                                           | :::                                                     |
+-------------------------------------------------+---------------------------------------------------------------------------------------------------------------------------+---------------------------------------------------------+
| ![Public                                        | [SetVertResByHeightVal](M_Intergraph_CoordSystems_ICoordSystem_SetVertResByHeightVal.htm)                                 | ::: summary                                             |
| method](../icons/pubmethod.gif "Public method") |                                                                                                                           | Sets the vertical storage resolution in reference to a  |
|                                                 |                                                                                                                           | height above the surface of the Earth.                  |
|                                                 |                                                                                                                           | :::                                                     |
+-------------------------------------------------+---------------------------------------------------------------------------------------------------------------------------+---------------------------------------------------------+
| ![Public                                        | [SetVertResByPaperHeightVal](M_Intergraph_CoordSystems_ICoordSystem_SetVertResByPaperHeightVal.htm)                       | ::: summary                                             |
| method](../icons/pubmethod.gif "Public method") |                                                                                                                           | Sets the vertical storage resolution in reference to a  |
|                                                 |                                                                                                                           | height above the paper plane scaled from the projection |
|                                                 |                                                                                                                           | plane which models the surface of the Earth.            |
|                                                 |                                                                                                                           | :::                                                     |
+-------------------------------------------------+---------------------------------------------------------------------------------------------------------------------------+---------------------------------------------------------+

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
[ICoordSystem Interface](T_Intergraph_CoordSystems_ICoordSystem.htm)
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
