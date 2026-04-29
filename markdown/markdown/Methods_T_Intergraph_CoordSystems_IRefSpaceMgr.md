::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::: pageBody
::::::::: {#TopicContent .topicContent}
+-----------------------------------------------------------------------+
| # IRefSpaceMgr Methods                                                |
+-----------------------------------------------------------------------+

[]{.introStyle}

The [IRefSpaceMgr](T_Intergraph_CoordSystems_IRefSpaceMgr.htm) type
exposes the following members.

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID0RBToggle
.collapseToggle}Methods]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID0RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID0RB', event)"
tabindex="0"}
:::

::: {#ID0RBSection .collapsibleSection}
+-------------------------------------------------+---------------------------------------------------------------------------------------------+-----------------------+
|                                                 | Name                                                                                        | Description           |
+=================================================+=============================================================================================+=======================+
| ![Public                                        | [GetMeridianConvergence](M_Intergraph_CoordSystems_IRefSpaceMgr_GetMeridianConvergence.htm) | ::: summary           |
| method](../icons/pubmethod.gif "Public method") |                                                                                             | Returns the meridian  |
|                                                 |                                                                                             | convergence of the    |
|                                                 |                                                                                             | projection reference  |
|                                                 |                                                                                             | space at a specified  |
|                                                 |                                                                                             | geographic point.     |
|                                                 |                                                                                             | This meridian         |
|                                                 |                                                                                             | convergence is the    |
|                                                 |                                                                                             | angle from the        |
|                                                 |                                                                                             | positive Y projection |
|                                                 |                                                                                             | space axis to         |
|                                                 |                                                                                             | geographic North.     |
|                                                 |                                                                                             | :::                   |
+-------------------------------------------------+---------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                        | [GetScaleFactors](M_Intergraph_CoordSystems_IRefSpaceMgr_GetScaleFactors.htm)               | ::: summary           |
| method](../icons/pubmethod.gif "Public method") |                                                                                             | Returns the scale     |
|                                                 |                                                                                             | factors of the        |
|                                                 |                                                                                             | projection reference  |
|                                                 |                                                                                             | space at a specified  |
|                                                 |                                                                                             | geographic point.     |
|                                                 |                                                                                             | These scale factors   |
|                                                 |                                                                                             | reflect the           |
|                                                 |                                                                                             | distortion along the  |
|                                                 |                                                                                             | projected parallel    |
|                                                 |                                                                                             | (k), along the        |
|                                                 |                                                                                             | projected meridian    |
|                                                 |                                                                                             | (h), and in the       |
|                                                 |                                                                                             | projected area (s).   |
|                                                 |                                                                                             | :::                   |
+-------------------------------------------------+---------------------------------------------------------------------------------------------+-----------------------+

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
[IRefSpaceMgr Interface](T_Intergraph_CoordSystems_IRefSpaceMgr.htm)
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
