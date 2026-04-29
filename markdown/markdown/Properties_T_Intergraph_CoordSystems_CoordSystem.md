::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::::: pageBody
::::::::::: {#TopicContent .topicContent}
+-----------------------------------------------------------------------+
| # CoordSystem Properties                                              |
+-----------------------------------------------------------------------+

[]{.introStyle}

The [CoordSystem](T_Intergraph_CoordSystems_CoordSystem.htm) type
exposes the following members.

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID0RBToggle
.collapseToggle}Properties]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID0RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID0RB', event)"
tabindex="0"}
:::

::: {#ID0RBSection .collapsibleSection}
+-------------------------------------------------------+------------------------------------------------------------------------------------+----------------------------------------------------------+
|                                                       | Name                                                                               | Description                                              |
+=======================================================+====================================================================================+==========================================================+
| ![Public                                              | [CRSName](P_Intergraph_CoordSystems_CoordSystem_CRSName.htm)                       | ::: summary                                              |
| property](../icons/pubproperty.gif "Public property") |                                                                                    | Returns a coordinate reference system name for user      |
|                                                       |                                                                                    | presentation.                                            |
|                                                       |                                                                                    | :::                                                      |
+-------------------------------------------------------+------------------------------------------------------------------------------------+----------------------------------------------------------+
| ![Public                                              | [InteropCoordSystem](P_Intergraph_CoordSystems_CoordSystem_InteropCoordSystem.htm) | ::: summary                                              |
| property](../icons/pubproperty.gif "Public property") |                                                                                    | This property returns the internal interop CoordSystem   |
|                                                       |                                                                                    | used in this implementation, in order for Intergraph     |
|                                                       |                                                                                    | assemblies outside of the Coordinate Systems deliverable |
|                                                       |                                                                                    | to be able to pass a reference to the interop            |
|                                                       |                                                                                    | CoordSystem object within their own API that may be      |
|                                                       |                                                                                    | built referencing the Coordinate Systems interop         |
|                                                       |                                                                                    | assembly. These users will need this property in the     |
|                                                       |                                                                                    | case where they are given a public                       |
|                                                       |                                                                                    | [CoordSystem](T_Intergraph_CoordSystems_CoordSystem.htm) |
|                                                       |                                                                                    | object and need to use it in the context of API that     |
|                                                       |                                                                                    | requires the interop CoordSystem object.                 |
|                                                       |                                                                                    | :::                                                      |
+-------------------------------------------------------+------------------------------------------------------------------------------------+----------------------------------------------------------+

[Top](#PageHeader)
:::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID1RBToggle
.collapseToggle}Explicit Interface Implementations]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID1RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID1RB', event)"
tabindex="0"}
:::

::: {#ID1RBSection .collapsibleSection}
+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------+------------------------------------------------------------+
|                                                                                         | Name                                                                                                                                             | Description                                                |
+=========================================================================================+==================================================================================================================================================+============================================================+
| ![Explicit interface                                                                    | [ICoordSystem[]{#LST7A9F4611_0}](P_Intergraph_CoordSystems_CoordSystem_Intergraph_CoordSystems_ICoordSystem_ApproxVertDataCenterAsHeightVal.htm) | ::: summary                                                |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                  | Sets or returns the approximate vertical data center       |
| property](../icons/privproperty.gif "Private property")                                 | ApproxVertDataCenterAsHeightVal                                                                                                                  | defined as a height value in meters.                       |
|                                                                                         |                                                                                                                                                  | :::                                                        |
+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------+------------------------------------------------------------+
| ![Explicit interface                                                                    | [ICoordSystem[]{#LST7A9F4611_1}](P_Intergraph_CoordSystems_CoordSystem_Intergraph_CoordSystems_ICoordSystem_BaseStorageType.htm)                 | ::: summary                                                |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                  | Sets or returns the base storage bond to a specified       |
| property](../icons/privproperty.gif "Private property")                                 | BaseStorageType                                                                                                                                  | reference space. This defines what in general use may be   |
|                                                                                         |                                                                                                                                                  | considered the overall type of the coordinate system.      |
|                                                                                         |                                                                                                                                                  | :::                                                        |
+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------+------------------------------------------------------------+
| ![Explicit interface                                                                    | [ICoordSystem[]{#LST7A9F4611_2}](P_Intergraph_CoordSystems_CoordSystem_Intergraph_CoordSystems_ICoordSystem_Description.htm)                     | ::: summary                                                |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                  | Sets or returns an information string that can be used to  |
| property](../icons/privproperty.gif "Private property")                                 | Description                                                                                                                                      | hold additional information for a particular coordinate    |
|                                                                                         |                                                                                                                                                  | system object with its unique parameters (the particular   |
|                                                                                         |                                                                                                                                                  | instance of the class whose implementation of this         |
|                                                                                         |                                                                                                                                                  | interface has been called).                                |
|                                                                                         |                                                                                                                                                  | :::                                                        |
+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------+------------------------------------------------------------+
| ![Explicit interface                                                                    | [ICoordSystem[]{#LST7A9F4611_3}](P_Intergraph_CoordSystems_CoordSystem_Intergraph_CoordSystems_ICoordSystem_GUID.htm)                            | ::: summary                                                |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                  | Sets or returns a unique identifier for the coordinate     |
| property](../icons/privproperty.gif "Private property")                                 | GUID                                                                                                                                             | system. This identifier is a 38-character string           |
|                                                                                         |                                                                                                                                                  | representation of the GUID in the form                     |
|                                                                                         |                                                                                                                                                  | {1234FE01-498D-1920-6788-1234567890AB}.                    |
|                                                                                         |                                                                                                                                                  | :::                                                        |
+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------+------------------------------------------------------------+
| ![Explicit interface                                                                    | [ICoordSystem[]{#LST7A9F4611_4}](P_Intergraph_CoordSystems_CoordSystem_Intergraph_CoordSystems_ICoordSystem_GUIDType.htm)                        | ::: summary                                                |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                  | Sets or returns the GUID type.                             |
| property](../icons/privproperty.gif "Private property")                                 | GUIDType                                                                                                                                         | :::                                                        |
+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------+------------------------------------------------------------+
| ![Explicit interface                                                                    | [ICoordSystem[]{#LST7A9F4611_5}](P_Intergraph_CoordSystems_CoordSystem_Intergraph_CoordSystems_ICoordSystem_HeightStorageType.htm)               | ::: summary                                                |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                  | Returns the storage of heights (sometimes called           |
| property](../icons/privproperty.gif "Private property")                                 | HeightStorageType                                                                                                                                | elevations) when the base storage bond has been defined to |
|                                                                                         |                                                                                                                                                  | bind storage to either the projected or geographic         |
|                                                                                         |                                                                                                                                                  | reference space. When the base storage bond has been       |
|                                                                                         |                                                                                                                                                  | defined to bind storage to the geocentric reference space  |
|                                                                                         |                                                                                                                                                  | this property is not directly descriptive of storage       |
|                                                                                         |                                                                                                                                                  | coordinates, but instead describes the height type for     |
|                                                                                         |                                                                                                                                                  | geographic coordinates derived from the storage            |
|                                                                                         |                                                                                                                                                  | coordinates.                                               |
|                                                                                         |                                                                                                                                                  | :::                                                        |
+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------+------------------------------------------------------------+
| ![Explicit interface                                                                    | [ICoordSystem[]{#LST7A9F4611_6}](P_Intergraph_CoordSystems_CoordSystem_Intergraph_CoordSystems_ICoordSystem_LonNormStorageOption.htm)            | ::: summary                                                |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                  | Sets or returns the storage normalization of longitude     |
| property](../icons/privproperty.gif "Private property")                                 | LonNormStorageOption                                                                                                                             | when the base storage bond has been defined to bind        |
|                                                                                         |                                                                                                                                                  | storage to the geographic reference space.                 |
|                                                                                         |                                                                                                                                                  | :::                                                        |
+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------+------------------------------------------------------------+
| ![Explicit interface                                                                    | [ICoordSystem[]{#LST7A9F4611_7}](P_Intergraph_CoordSystems_CoordSystem_Intergraph_CoordSystems_ICoordSystem_Name.htm)                            | ::: summary                                                |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                  | Sets or returns an information string that can be used to  |
| property](../icons/privproperty.gif "Private property")                                 | Name                                                                                                                                             | hold a name for a particular coordinate system object with |
|                                                                                         |                                                                                                                                                  | its unique parameters (the particular instance of the      |
|                                                                                         |                                                                                                                                                  | class whose implementation of this interface has been      |
|                                                                                         |                                                                                                                                                  | called).                                                   |
|                                                                                         |                                                                                                                                                  | :::                                                        |
+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------+------------------------------------------------------------+
| ![Explicit interface                                                                    | [ICoordSystem[]{#LST7A9F4611_8}](P_Intergraph_CoordSystems_CoordSystem_Intergraph_CoordSystems_ICoordSystem_RefSpaceMgr.htm)                     | ::: summary                                                |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                  | Returns the                                                |
| property](../icons/privproperty.gif "Private property")                                 | RefSpaceMgr                                                                                                                                      | [IRefSpaceMgr](T_Intergraph_CoordSystems_IRefSpaceMgr.htm) |
|                                                                                         |                                                                                                                                                  | interface for the given                                    |
|                                                                                         |                                                                                                                                                  | [ICoordSystem](T_Intergraph_CoordSystems_ICoordSystem.htm) |
|                                                                                         |                                                                                                                                                  | interface. This                                            |
|                                                                                         |                                                                                                                                                  | [IRefSpaceMgr](T_Intergraph_CoordSystems_IRefSpaceMgr.htm) |
|                                                                                         |                                                                                                                                                  | interface is the means by which the                        |
|                                                                                         |                                                                                                                                                  | [ICoordSystem](T_Intergraph_CoordSystems_ICoordSystem.htm) |
|                                                                                         |                                                                                                                                                  | interface defines and manages the set of reference spaces  |
|                                                                                         |                                                                                                                                                  | based on a common geodetic datum and a set of algorithms   |
|                                                                                         |                                                                                                                                                  | for transforming coordinate points among the members of    |
|                                                                                         |                                                                                                                                                  | that local set of reference spaces.                        |
|                                                                                         |                                                                                                                                                  | :::                                                        |
+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------+------------------------------------------------------------+
| ![Explicit interface                                                                    | [ICoordSystem[]{#LST7A9F4611_9}](P_Intergraph_CoordSystems_CoordSystem_Intergraph_CoordSystems_ICoordSystem_StorageToCompMatrix.htm)             | ::: summary                                                |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                  | Sets or returns the transformation from storage            |
| property](../icons/privproperty.gif "Private property")                                 | StorageToCompMatrix                                                                                                                              | coordinates to computational base coordinates. The 4 x 4   |
|                                                                                         |                                                                                                                                                  | matrix consists of an array of 16 Double values arranged   |
|                                                                                         |                                                                                                                                                  | in column-major order.                                     |
|                                                                                         |                                                                                                                                                  | :::                                                        |
+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------+------------------------------------------------------------+
| ![Explicit interface                                                                    | [ICoordSystem[]{#LST7A9F4611_10}](P_Intergraph_CoordSystems_CoordSystem_Intergraph_CoordSystems_ICoordSystem_StorageToHeightScale.htm)           | ::: summary                                                |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                  | Returns the current scale factor between storage           |
| property](../icons/privproperty.gif "Private property")                                 | StorageToHeightScale                                                                                                                             | coordinates and height value in meters.                    |
|                                                                                         |                                                                                                                                                  | :::                                                        |
+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------+------------------------------------------------------------+
| ![Explicit interface                                                                    | [ICoordSystem[]{#LST7A9F4611_11}](P_Intergraph_CoordSystems_CoordSystem_Intergraph_CoordSystems_ICoordSystem_StorageToPaperScale.htm)            | ::: summary                                                |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                  | Returns the current scale factor between storage and       |
| property](../icons/privproperty.gif "Private property")                                 | StorageToPaperScale                                                                                                                              | meters on the scaled paper plane.                          |
|                                                                                         |                                                                                                                                                  | :::                                                        |
+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------+------------------------------------------------------------+
| ![Explicit interface                                                                    | [ICoordSystem[]{#LST7A9F4611_12}](P_Intergraph_CoordSystems_CoordSystem_Intergraph_CoordSystems_ICoordSystem_StorageToProjectionScale.htm)       | ::: summary                                                |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                  | Returns the current scale factor between storage and       |
| property](../icons/privproperty.gif "Private property")                                 | StorageToProjectionScale                                                                                                                         | projection values.                                         |
|                                                                                         |                                                                                                                                                  | :::                                                        |
+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------+------------------------------------------------------------+
| ![Explicit interface                                                                    | [ILinkableTransformation[]{#LST7A9F4611_13}](P_Intergraph_CoordSystems_CoordSystem_Intergraph_CoordSystems_ILinkableTransformation_Type.htm)     | ::: summary                                                |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                  | Returns the type of transformations provided by the given  |
| property](../icons/privproperty.gif "Private property")                                 | Type                                                                                                                                             | implementation of the interface (for example, datum        |
|                                                                                         |                                                                                                                                                  | transformations, coordinate system transformations,        |
|                                                                                         |                                                                                                                                                  | least-squares-derived transformations, etc.).              |
|                                                                                         |                                                                                                                                                  | :::                                                        |
+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------+------------------------------------------------------------+

[Top](#PageHeader)
:::

::: {#seeAlsoSection .collapsibleAreaRegion}
[![](../icons/SectionExpanded.png){#ID2RBToggle .collapseToggle}See
Also]{.collapsibleRegionTitle onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::::: {#ID2RBSection .collapsibleSection}
#### Reference {#reference .subHeading}

::: seeAlsoStyle
[CoordSystem Class](T_Intergraph_CoordSystems_CoordSystem.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::
:::::
:::::::::::
::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
