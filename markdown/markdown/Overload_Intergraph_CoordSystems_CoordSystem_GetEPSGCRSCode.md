::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::: pageBody
::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  CoordSystem[]{#LST342D1C5_0}
  GetEPSGCRSCode Method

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
+-------------------------------------------------+----------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------+
|                                                 | Name                                                                                                                 | Description                                                                         |
+=================================================+======================================================================================================================+=====================================================================================+
| ![Public                                        | [GetEPSGCRSCode[]{#LST342D1C5_1}](M_Intergraph_CoordSystems_CoordSystem_GetEPSGCRSCode.htm)                          | ::: summary                                                                         |
| method](../icons/pubmethod.gif "Public method") |                                                                                                                      | Returns the defining EPSG Coordinate Reference System code for the current          |
|                                                 |                                                                                                                      | [CoordSystem](T_Intergraph_CoordSystems_CoordSystem.htm) Object.                    |
|                                                 |                                                                                                                      | :::                                                                                 |
+-------------------------------------------------+----------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------+
| ![Public                                        | [GetEPSGCRSCode(CSEPSGCRSTypeConstants[]{#LST342D1C5_2}](M_Intergraph_CoordSystems_CoordSystem_GetEPSGCRSCode_1.htm) | ::: summary                                                                         |
| method](../icons/pubmethod.gif "Public method") |                                                                                                                      | Returns the defining EPSG Coordinate Reference System code for the current          |
|                                                 | , Boolean[]{#LST342D1C5_3}                                                                                           | [CoordSystem](T_Intergraph_CoordSystems_CoordSystem.htm) Object, along with the CRS |
|                                                 |                                                                                                                      | type of that code. Also returns an indication of whether the method needed to       |
|                                                 | )                                                                                                                    | recalculate the CRS code because some defining property had changed after the code  |
|                                                 |                                                                                                                      | was previously defined. That previous definition could be either the result of a    |
|                                                 |                                                                                                                      | call to the                                                                         |
|                                                 |                                                                                                                      | [FromEPSGCRSCode(Int32)](M_Intergraph_CoordSystems_CoordSystem_FromEPSGCRSCode.htm) |
|                                                 |                                                                                                                      | method or the result of a previous recalculation by this method.                    |
|                                                 |                                                                                                                      | :::                                                                                 |
+-------------------------------------------------+----------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------+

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
