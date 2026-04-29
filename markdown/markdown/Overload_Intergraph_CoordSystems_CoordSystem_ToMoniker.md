::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::: pageBody
::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  CoordSystem[]{#LSTBCAFA646_0}
  ToMoniker Method

  -----------------------------------------------------------------------

[]{.introStyle}

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID0RBToggle
.collapseToggle}Overload List]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID0RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID0RB', event)"
tabindex="0"}
:::

::: {#ID0RBSection .collapsibleSection}
+-------------------------------------------------+------------------------------------------------------------------------------------+----------------------------------------------------------+
|                                                 | Name                                                                               | Description                                              |
+=================================================+====================================================================================+==========================================================+
| ![Public                                        | [ToMoniker[]{#LSTBCAFA646_1}](M_Intergraph_CoordSystems_CoordSystem_ToMoniker.htm) | ::: summary                                              |
| method](../icons/pubmethod.gif "Public method") |                                                                                    | Returns a GeoKey moniker string from the current         |
|                                                 |                                                                                    | [CoordSystem](T_Intergraph_CoordSystems_CoordSystem.htm) |
|                                                 |                                                                                    | Object. This moniker will be produced from the object\'s |
|                                                 |                                                                                    | cached moniker, if possible. If the cached moniker       |
|                                                 |                                                                                    | exists, is usable, and does not contain vertical         |
|                                                 |                                                                                    | information then the moniker will be horizontal-only.    |
|                                                 |                                                                                    | Otherwise, the moniker will contain both horizontal and  |
|                                                 |                                                                                    | vertical information.                                    |
|                                                 |                                                                                    | :::                                                      |
+-------------------------------------------------+------------------------------------------------------------------------------------+----------------------------------------------------------+
| ![Public                                        | [ToMoniker(Boolean)](M_Intergraph_CoordSystems_CoordSystem_ToMoniker_1.htm)        | ::: summary                                              |
| method](../icons/pubmethod.gif "Public method") |                                                                                    | Returns a GeoKey moniker string from the current         |
|                                                 |                                                                                    | [CoordSystem](T_Intergraph_CoordSystems_CoordSystem.htm) |
|                                                 |                                                                                    | Object. If the cached moniker is ignored the moniker     |
|                                                 |                                                                                    | will be regenerated from the object\'s instance data and |
|                                                 |                                                                                    | will contain both horizontal and vertical information.   |
|                                                 |                                                                                    | If the object\'s cached moniker is used and it contained |
|                                                 |                                                                                    | no vertical information then only horizontal information |
|                                                 |                                                                                    | will be returned.                                        |
|                                                 |                                                                                    | :::                                                      |
+-------------------------------------------------+------------------------------------------------------------------------------------+----------------------------------------------------------+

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
[CoordSystem Class](T_Intergraph_CoordSystems_CoordSystem.htm)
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
