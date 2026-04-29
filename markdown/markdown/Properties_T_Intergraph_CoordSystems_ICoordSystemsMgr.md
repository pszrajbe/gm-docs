::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::: pageBody
::::::::: {#TopicContent .topicContent}
+-----------------------------------------------------------------------+
| # ICoordSystemsMgr Properties                                         |
+-----------------------------------------------------------------------+

[]{.introStyle}

The [ICoordSystemsMgr](T_Intergraph_CoordSystems_ICoordSystemsMgr.htm)
type exposes the following members.

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID0RBToggle
.collapseToggle}Properties]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID0RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID0RB', event)"
tabindex="0"}
:::

::: {#ID0RBSection .collapsibleSection}
+-------------------------------------------------------+---------------------------------------------------------------------------------------+--------------------------------------------------------------------------+
|                                                       | Name                                                                                  | Description                                                              |
+=======================================================+=======================================================================================+==========================================================================+
| ![Public                                              | [AltPathDictionary](P_Intergraph_CoordSystems_ICoordSystemsMgr_AltPathDictionary.htm) | ::: summary                                                              |
| property](../icons/pubproperty.gif "Public property") |                                                                                       | Dictionary of named                                                      |
|                                                       |                                                                                       | [IAltCoordSystemPath](T_Intergraph_CoordSystems_IAltCoordSystemPath.htm) |
|                                                       |                                                                                       | interface references.                                                    |
|                                                       |                                                                                       | :::                                                                      |
+-------------------------------------------------------+---------------------------------------------------------------------------------------+--------------------------------------------------------------------------+
| ![Public                                              | [BaseCoordSystem](P_Intergraph_CoordSystems_ICoordSystemsMgr_BaseCoordSystem.htm)     | ::: summary                                                              |
| property](../icons/pubproperty.gif "Public property") |                                                                                       | Returns the [ICoordSystem](T_Intergraph_CoordSystems_ICoordSystem.htm)   |
|                                                       |                                                                                       | interface for the base coordinate system. The base coordinate system is  |
|                                                       |                                                                                       | the central coordinate system to which all of the alternate coordinate   |
|                                                       |                                                                                       | system paths managed by this                                             |
|                                                       |                                                                                       | [ICoordSystemsMgr](T_Intergraph_CoordSystems_ICoordSystemsMgr.htm)       |
|                                                       |                                                                                       | interface connect, thus allowing point transformations from the base     |
|                                                       |                                                                                       | coordinate system's reference spaces to alternate reference spaces (and  |
|                                                       |                                                                                       | vice versa).                                                             |
|                                                       |                                                                                       | :::                                                                      |
+-------------------------------------------------------+---------------------------------------------------------------------------------------+--------------------------------------------------------------------------+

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
[ICoordSystemsMgr
Interface](T_Intergraph_CoordSystems_ICoordSystemsMgr.htm)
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
