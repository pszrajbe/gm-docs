::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::: {#TopicContent .topicContent}
+-----------------------------------------------------------------------+
| # ICoordSystem Interface                                              |
+-----------------------------------------------------------------------+

[]{.introStyle}

::: summary
The [ICoordSystem]{.selflink} interface defines a GIS coordinate system.
Its characteristics include the storage resolution, center shift, and
tie to either the projection, geographic, or geocentric reference space.

The [ICoordSystem]{.selflink} interface provides an
[IRefSpaceMgr](T_Intergraph_CoordSystems_IRefSpaceMgr.htm) interface
which, in turn, provides further interfaces used to define the
geographic space, projection space, paper space, and units and format
specifications.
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
public interface ICoordSystem
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Public Interface ICoordSystem
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
public interface class ICoordSystem
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
type ICoordSystem =  interface end
```
:::
:::::::::
:::::::::::::::
::::::::::::::::

The [ICoordSystem]{.selflink} type exposes the following members.

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Properties]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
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
|                                                       |                                                                                                               | interface for the given [ICoordSystem]{.selflink}          |
|                                                       |                                                                                                               | interface. This                                            |
|                                                       |                                                                                                               | [IRefSpaceMgr](T_Intergraph_CoordSystems_IRefSpaceMgr.htm) |
|                                                       |                                                                                                               | interface is the means by which the                        |
|                                                       |                                                                                                               | [ICoordSystem]{.selflink} interface defines and manages    |
|                                                       |                                                                                                               | the set of reference spaces based on a common geodetic     |
|                                                       |                                                                                                               | datum and a set of algorithms for transforming coordinate  |
|                                                       |                                                                                                               | points among the members of that local set of reference    |
|                                                       |                                                                                                               | spaces.                                                    |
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

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID3RBToggle
.collapseToggle}Methods]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID3RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID3RB', event)"
tabindex="0"}
:::

::: {#ID3RBSection .collapsibleSection}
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
[![](../icons/SectionExpanded.png){#ID4RBToggle .collapseToggle}See
Also]{.collapsibleRegionTitle onclick="SectionExpandCollapse('ID4RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID4RB', event)"
tabindex="0"}
:::

:::: {#ID4RBSection .collapsibleSection}
#### Reference {#reference .subHeading}

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::
::::
::::::::::::::::::::::::::
:::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
