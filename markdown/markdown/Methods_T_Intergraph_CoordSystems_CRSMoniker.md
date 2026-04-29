::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::: pageBody
::::::::: {#TopicContent .topicContent}
+-----------------------------------------------------------------------+
| # CRSMoniker Methods                                                  |
+-----------------------------------------------------------------------+

[]{.introStyle}

The [CRSMoniker](T_Intergraph_CoordSystems_CRSMoniker.htm) type exposes
the following members.

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID0RBToggle
.collapseToggle}Methods]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID0RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID0RB', event)"
tabindex="0"}
:::

::: {#ID0RBSection .collapsibleSection}
+---------------------------------------------------------+---------------------------------------------------------------------------------------------------------------+-----------------------+
|                                                         | Name                                                                                                          | Description           |
+=========================================================+===============================================================================================================+=======================+
| ![Public                                                | [AxesAreSwapped](M_Intergraph_CoordSystems_CRSMoniker_AxesAreSwapped.htm)                                     | ::: summary           |
| method](../icons/pubmethod.gif "Public method")![Static |                                                                                                               | Determines if the CRS |
| member](../icons/static.gif "Static member")            |                                                                                                               | moniker string        |
|                                                         |                                                                                                               | identifies a          |
|                                                         |                                                                                                               | coordinate reference  |
|                                                         |                                                                                                               | system with           |
|                                                         |                                                                                                               | \"swapped\" axis      |
|                                                         |                                                                                                               | order. A coordinate   |
|                                                         |                                                                                                               | reference system has  |
|                                                         |                                                                                                               | \"swapped\" axis      |
|                                                         |                                                                                                               | order if the axes of  |
|                                                         |                                                                                                               | the horizontal        |
|                                                         |                                                                                                               | coordinate system are |
|                                                         |                                                                                                               | opposite of the       |
|                                                         |                                                                                                               | conventional order.   |
|                                                         |                                                                                                               | Examples of           |
|                                                         |                                                                                                               | conventional axis     |
|                                                         |                                                                                                               | order are (x,y),      |
|                                                         |                                                                                                               | (East, North), (Lon,  |
|                                                         |                                                                                                               | Lat), etc. Note that  |
|                                                         |                                                                                                               | axis order and axis   |
|                                                         |                                                                                                               | direction are not the |
|                                                         |                                                                                                               | same thing. A         |
|                                                         |                                                                                                               | horizontal coordinate |
|                                                         |                                                                                                               | system with (West,    |
|                                                         |                                                                                                               | South) axis order has |
|                                                         |                                                                                                               | a conventional order. |
|                                                         |                                                                                                               | :::                   |
+---------------------------------------------------------+---------------------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                                | [IsCRSMonikerEssentiallyIdentical](M_Intergraph_CoordSystems_CRSMoniker_IsCRSMonikerEssentiallyIdentical.htm) | ::: summary           |
| method](../icons/pubmethod.gif "Public method")![Static |                                                                                                               | Compare two CRS       |
| member](../icons/static.gif "Static member")            |                                                                                                               | monikers whether they |
|                                                         |                                                                                                               | are essentially       |
|                                                         |                                                                                                               | identical.            |
|                                                         |                                                                                                               | :::                   |
+---------------------------------------------------------+---------------------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                                | [SwapAxisOrder](M_Intergraph_CoordSystems_CRSMoniker_SwapAxisOrder.htm)                                       | ::: summary           |
| method](../icons/pubmethod.gif "Public method")![Static |                                                                                                               | Swap the axis order   |
| member](../icons/static.gif "Static member")            |                                                                                                               | of the horizontal     |
|                                                         |                                                                                                               | coordinate system of  |
|                                                         |                                                                                                               | a CRS moniker string. |
|                                                         |                                                                                                               | :::                   |
+---------------------------------------------------------+---------------------------------------------------------------------------------------------------------------+-----------------------+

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
[CRSMoniker Class](T_Intergraph_CoordSystems_CRSMoniker.htm)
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
