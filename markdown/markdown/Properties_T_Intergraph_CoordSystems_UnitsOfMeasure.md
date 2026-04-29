::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::: pageBody
::::::::: {#TopicContent .topicContent}
+-----------------------------------------------------------------------+
| # UnitsOfMeasure Properties                                           |
+-----------------------------------------------------------------------+

[]{.introStyle}

The [UnitsOfMeasure](T_Intergraph_CoordSystems_UnitsOfMeasure.htm) type
exposes the following members.

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID0RBToggle
.collapseToggle}Properties]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID0RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID0RB', event)"
tabindex="0"}
:::

::: {#ID0RBSection .collapsibleSection}
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+----------------------------------------------------------------+
|                                                       | Name                                                                                        | Description                                                    |
+=======================================================+=============================================================================================+================================================================+
| ![Public                                              | [InteropUnitsOfMeasure](P_Intergraph_CoordSystems_UnitsOfMeasure_InteropUnitsOfMeasure.htm) | ::: summary                                                    |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | This property returns the internal interop UnitsOfMeasure used |
|                                                       |                                                                                             | in this implementation, in order for Intergraph assemblies     |
|                                                       |                                                                                             | outside of the Coordinate Systems deliverable to be able to    |
|                                                       |                                                                                             | pass a reference to the interop UnitsOfMeasure object within   |
|                                                       |                                                                                             | their own API that may be built referencing the Coordinate     |
|                                                       |                                                                                             | Systems interop assembly. These users will need this property  |
|                                                       |                                                                                             | in the case where they are given a public                      |
|                                                       |                                                                                             | [UnitsOfMeasure](T_Intergraph_CoordSystems_UnitsOfMeasure.htm) |
|                                                       |                                                                                             | object and need to use it in the context of API that requires  |
|                                                       |                                                                                             | the interop UnitsOfMeasure object.                             |
|                                                       |                                                                                             | :::                                                            |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+----------------------------------------------------------------+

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
[UnitsOfMeasure Class](T_Intergraph_CoordSystems_UnitsOfMeasure.htm)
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
