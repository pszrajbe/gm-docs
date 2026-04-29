::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::: pageBody
::::::::: {#TopicContent .topicContent}
+-----------------------------------------------------------------------+
| # ICoordSystem Properties                                             |
+-----------------------------------------------------------------------+

[]{.introStyle}

The [ICoordSystem](T_Intergraph_CoordSystems_ICoordSystem.htm) type
exposes the following members.

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID0RBToggle
.collapseToggle}Properties]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID0RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID0RB', event)"
tabindex="0"}
:::

::: {#ID0RBSection .collapsibleSection}
+-------------------------------------------------------+---------------------------------------------------------------------------------------------------------------+------------------------------------------------------------+
|                                                       | Name                                                                                                          | Description                                                |
+=======================================================+===============================================================================================================+============================================================+
| ![Public                                              | [ApproxVertDataCenterAsHeightVal](P_Intergraph_CoordSystems_ICoordSystem_ApproxVertDataCenterAsHeightVal.htm) | ::: summary                                                |
| property](../icons/pubproperty.gif "Public property") |                                                                                                               | Sets or returns the approximate vertical data center       |
|                                                       |                                                                                                               | defined as a height value in meters.                       |
|                                                       |                                                                                                               | :::                                                        |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------------------------+------------------------------------------------------------+
| ![Public                                              | [BaseStorageType](P_Intergraph_CoordSystems_ICoordSystem_BaseStorageType.htm)                                 | ::: summary                                                |
| property](../icons/pubproperty.gif "Public property") |                                                                                                               | Sets or returns the base storage bond to a specified       |
|                                                       |                                                                                                               | reference space. This defines what in general use may be   |
|                                                       |                                                                                                               | considered the overall type of the coordinate system.      |
|                                                       |                                                                                                               | :::                                                        |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------------------------+------------------------------------------------------------+
| ![Public                                              | [Description](P_Intergraph_CoordSystems_ICoordSystem_Description.htm)                                         | ::: summary                                                |
| property](../icons/pubproperty.gif "Public property") |                                                                                                               | Sets or returns an information string that can be used to  |
|                                                       |                                                                                                               | hold additional information for a particular coordinate    |
|                                                       |                                                                                                               | system object with its unique parameters (the particular   |
|                                                       |                                                                                                               | instance of the class whose implementation of this         |
|                                                       |                                                                                                               | interface has been called).                                |
|                                                       |                                                                                                               | :::                                                        |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------------------------+------------------------------------------------------------+
| ![Public                                              | [GUID](P_Intergraph_CoordSystems_ICoordSystem_GUID.htm)                                                       | ::: summary                                                |
| property](../icons/pubproperty.gif "Public property") |                                                                                                               | Sets or returns a unique identifier for the coordinate     |
|                                                       |                                                                                                               | system. This identifier is a 38-character string           |
|                                                       |                                                                                                               | representation of the GUID in the form                     |
|                                                       |                                                                                                               | {1234FE01-498D-1920-6788-1234567890AB}.                    |
|                                                       |                                                                                                               | :::                                                        |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------------------------+------------------------------------------------------------+
| ![Public                                              | [GUIDType](P_Intergraph_CoordSystems_ICoordSystem_GUIDType.htm)                                               | ::: summary                                                |
| property](../icons/pubproperty.gif "Public property") |                                                                                                               | Sets or returns the GUID type.                             |
|                                                       |                                                                                                               | :::                                                        |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------------------------+------------------------------------------------------------+
| ![Public                                              | [HeightStorageType](P_Intergraph_CoordSystems_ICoordSystem_HeightStorageType.htm)                             | ::: summary                                                |
| property](../icons/pubproperty.gif "Public property") |                                                                                                               | Returns the storage of heights (sometimes called           |
|                                                       |                                                                                                               | elevations) when the base storage bond has been defined to |
|                                                       |                                                                                                               | bind storage to either the projected or geographic         |
|                                                       |                                                                                                               | reference space. When the base storage bond has been       |
|                                                       |                                                                                                               | defined to bind storage to the geocentric reference space  |
|                                                       |                                                                                                               | this property is not directly descriptive of storage       |
|                                                       |                                                                                                               | coordinates, but instead describes the height type for     |
|                                                       |                                                                                                               | geographic coordinates derived from the storage            |
|                                                       |                                                                                                               | coordinates.                                               |
|                                                       |                                                                                                               | :::                                                        |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------------------------+------------------------------------------------------------+
| ![Public                                              | [LonNormStorageOption](P_Intergraph_CoordSystems_ICoordSystem_LonNormStorageOption.htm)                       | ::: summary                                                |
| property](../icons/pubproperty.gif "Public property") |                                                                                                               | Sets or returns the storage normalization of longitude     |
|                                                       |                                                                                                               | when the base storage bond has been defined to bind        |
|                                                       |                                                                                                               | storage to the geographic reference space.                 |
|                                                       |                                                                                                               | :::                                                        |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------------------------+------------------------------------------------------------+
| ![Public                                              | [Name](P_Intergraph_CoordSystems_ICoordSystem_Name.htm)                                                       | ::: summary                                                |
| property](../icons/pubproperty.gif "Public property") |                                                                                                               | Sets or returns an information string that can be used to  |
|                                                       |                                                                                                               | hold a name for a particular coordinate system object with |
|                                                       |                                                                                                               | its unique parameters (the particular instance of the      |
|                                                       |                                                                                                               | class whose implementation of this interface has been      |
|                                                       |                                                                                                               | called).                                                   |
|                                                       |                                                                                                               | :::                                                        |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------------------------+------------------------------------------------------------+
| ![Public                                              | [RefSpaceMgr](P_Intergraph_CoordSystems_ICoordSystem_RefSpaceMgr.htm)                                         | ::: summary                                                |
| property](../icons/pubproperty.gif "Public property") |                                                                                                               | Returns the                                                |
|                                                       |                                                                                                               | [IRefSpaceMgr](T_Intergraph_CoordSystems_IRefSpaceMgr.htm) |
|                                                       |                                                                                                               | interface for the given                                    |
|                                                       |                                                                                                               | [ICoordSystem](T_Intergraph_CoordSystems_ICoordSystem.htm) |
|                                                       |                                                                                                               | interface. This                                            |
|                                                       |                                                                                                               | [IRefSpaceMgr](T_Intergraph_CoordSystems_IRefSpaceMgr.htm) |
|                                                       |                                                                                                               | interface is the means by which the                        |
|                                                       |                                                                                                               | [ICoordSystem](T_Intergraph_CoordSystems_ICoordSystem.htm) |
|                                                       |                                                                                                               | interface defines and manages the set of reference spaces  |
|                                                       |                                                                                                               | based on a common geodetic datum and a set of algorithms   |
|                                                       |                                                                                                               | for transforming coordinate points among the members of    |
|                                                       |                                                                                                               | that local set of reference spaces.                        |
|                                                       |                                                                                                               | :::                                                        |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------------------------+------------------------------------------------------------+
| ![Public                                              | [StorageToCompMatrix](P_Intergraph_CoordSystems_ICoordSystem_StorageToCompMatrix.htm)                         | ::: summary                                                |
| property](../icons/pubproperty.gif "Public property") |                                                                                                               | Sets or returns the transformation from storage            |
|                                                       |                                                                                                               | coordinates to computational base coordinates. The 4 x 4   |
|                                                       |                                                                                                               | matrix consists of an array of 16 Double values arranged   |
|                                                       |                                                                                                               | in column-major order.                                     |
|                                                       |                                                                                                               | :::                                                        |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------------------------+------------------------------------------------------------+
| ![Public                                              | [StorageToHeightScale](P_Intergraph_CoordSystems_ICoordSystem_StorageToHeightScale.htm)                       | ::: summary                                                |
| property](../icons/pubproperty.gif "Public property") |                                                                                                               | Returns the current scale factor between storage           |
|                                                       |                                                                                                               | coordinates and height value in meters.                    |
|                                                       |                                                                                                               | :::                                                        |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------------------------+------------------------------------------------------------+
| ![Public                                              | [StorageToPaperScale](P_Intergraph_CoordSystems_ICoordSystem_StorageToPaperScale.htm)                         | ::: summary                                                |
| property](../icons/pubproperty.gif "Public property") |                                                                                                               | Returns the current scale factor between storage and       |
|                                                       |                                                                                                               | meters on the scaled paper plane.                          |
|                                                       |                                                                                                               | :::                                                        |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------------------------+------------------------------------------------------------+
| ![Public                                              | [StorageToProjectionScale](P_Intergraph_CoordSystems_ICoordSystem_StorageToProjectionScale.htm)               | ::: summary                                                |
| property](../icons/pubproperty.gif "Public property") |                                                                                                               | Returns the current scale factor between storage and       |
|                                                       |                                                                                                               | projection values.                                         |
|                                                       |                                                                                                               | :::                                                        |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------------------------+------------------------------------------------------------+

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
