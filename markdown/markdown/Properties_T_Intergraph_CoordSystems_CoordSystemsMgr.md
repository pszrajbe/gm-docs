::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::::: pageBody
::::::::::: {#TopicContent .topicContent}
+-----------------------------------------------------------------------+
| # CoordSystemsMgr Properties                                          |
+-----------------------------------------------------------------------+

[]{.introStyle}

The [CoordSystemsMgr](T_Intergraph_CoordSystems_CoordSystemsMgr.htm)
type exposes the following members.

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID0RBToggle
.collapseToggle}Properties]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID0RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID0RB', event)"
tabindex="0"}
:::

::: {#ID0RBSection .collapsibleSection}
+-------------------------------------------------------+------------------------------------------------------------------------------------------------+------------------------------------------------------------------+
|                                                       | Name                                                                                           | Description                                                      |
+=======================================================+================================================================================================+==================================================================+
| ![Public                                              | [InteropCoordSystemsMgr](P_Intergraph_CoordSystems_CoordSystemsMgr_InteropCoordSystemsMgr.htm) | ::: summary                                                      |
| property](../icons/pubproperty.gif "Public property") |                                                                                                | This property returns the internal interop CoordSystemsMgr used  |
|                                                       |                                                                                                | in this implementation, in order for Intergraph assemblies       |
|                                                       |                                                                                                | outside of the Coordinate Systems deliverable to be able to pass |
|                                                       |                                                                                                | a reference to the interop CoordSystemsMgr object within their   |
|                                                       |                                                                                                | own API that may be built referencing the Coordinate Systems     |
|                                                       |                                                                                                | interop assembly. These users will need this property in the     |
|                                                       |                                                                                                | case where they are given a public                               |
|                                                       |                                                                                                | [CoordSystemsMgr](T_Intergraph_CoordSystems_CoordSystemsMgr.htm) |
|                                                       |                                                                                                | object and need to use it in the context of API that requires    |
|                                                       |                                                                                                | the interop CoordSystemsMgr object.                              |
|                                                       |                                                                                                | :::                                                              |
+-------------------------------------------------------+------------------------------------------------------------------------------------------------+------------------------------------------------------------------+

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
+-----------------------------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------------------------------------+--------------------------------------------------------------------------+
|                                                                                         | Name                                                                                                                                          | Description                                                              |
+=========================================================================================+===============================================================================================================================================+==========================================================================+
| ![Explicit interface                                                                    | [ICoordSystemsMgr[]{#LST917A950_0}](P_Intergraph_CoordSystems_CoordSystemsMgr_Intergraph_CoordSystems_ICoordSystemsMgr_AltPathDictionary.htm) | ::: summary                                                              |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                               | Dictionary of named                                                      |
| property](../icons/privproperty.gif "Private property")                                 | AltPathDictionary                                                                                                                             | [IAltCoordSystemPath](T_Intergraph_CoordSystems_IAltCoordSystemPath.htm) |
|                                                                                         |                                                                                                                                               | interface references.                                                    |
|                                                                                         |                                                                                                                                               | :::                                                                      |
+-----------------------------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------------------------------------+--------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [ICoordSystemsMgr[]{#LST917A950_1}](P_Intergraph_CoordSystems_CoordSystemsMgr_Intergraph_CoordSystems_ICoordSystemsMgr_BaseCoordSystem.htm)   | ::: summary                                                              |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                               | Returns the [ICoordSystem](T_Intergraph_CoordSystems_ICoordSystem.htm)   |
| property](../icons/privproperty.gif "Private property")                                 | BaseCoordSystem                                                                                                                               | interface for the base coordinate system. The base coordinate system is  |
|                                                                                         |                                                                                                                                               | the central coordinate system to which all of the alternate coordinate   |
|                                                                                         |                                                                                                                                               | system paths managed by this                                             |
|                                                                                         |                                                                                                                                               | [ICoordSystemsMgr](T_Intergraph_CoordSystems_ICoordSystemsMgr.htm)       |
|                                                                                         |                                                                                                                                               | interface connect, thus allowing point transformations from the base     |
|                                                                                         |                                                                                                                                               | coordinate system's reference spaces to alternate reference spaces (and  |
|                                                                                         |                                                                                                                                               | vice versa).                                                             |
|                                                                                         |                                                                                                                                               | :::                                                                      |
+-----------------------------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------------------------------------+--------------------------------------------------------------------------+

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
[CoordSystemsMgr Class](T_Intergraph_CoordSystems_CoordSystemsMgr.htm)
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
