::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::: pageBody
::::::::: {#TopicContent .topicContent}
+-----------------------------------------------------------------------+
| # IAltCoordSystemPath Properties                                      |
+-----------------------------------------------------------------------+

[]{.introStyle}

The
[IAltCoordSystemPath](T_Intergraph_CoordSystems_IAltCoordSystemPath.htm)
type exposes the following members.

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID0RBToggle
.collapseToggle}Properties]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID0RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID0RB', event)"
tabindex="0"}
:::

::: {#ID0RBSection .collapsibleSection}
+-------------------------------------------------------+------------------------------------------------------------------------------------------------------------------------+----------------------------------------------------------------------------------+
|                                                       | Name                                                                                                                   | Description                                                                      |
+=======================================================+========================================================================================================================+==================================================================================+
| ![Public                                              | [LinkableTransformationDictionary](P_Intergraph_CoordSystems_IAltCoordSystemPath_LinkableTransformationDictionary.htm) | ::: summary                                                                      |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                        | Dictionary of named                                                              |
|                                                       |                                                                                                                        | [ILinkableTransformation](T_Intergraph_CoordSystems_ILinkableTransformation.htm) |
|                                                       |                                                                                                                        | interface references. Each such interface is supported by a particular type of   |
|                                                       |                                                                                                                        | transformation-capable object.                                                   |
|                                                       |                                                                                                                        | :::                                                                              |
+-------------------------------------------------------+------------------------------------------------------------------------------------------------------------------------+----------------------------------------------------------------------------------+
| ![Public                                              | [TransformationChain](P_Intergraph_CoordSystems_IAltCoordSystemPath_TransformationChain.htm)                           | ::: summary                                                                      |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                        | Ordered list of                                                                  |
|                                                       |                                                                                                                        | [ILinkableTransformation](T_Intergraph_CoordSystems_ILinkableTransformation.htm) |
|                                                       |                                                                                                                        | interface references. This chain of transformations exists so that when the      |
|                                                       |                                                                                                                        | object that implements this                                                      |
|                                                       |                                                                                                                        | [IAltCoordSystemPath](T_Intergraph_CoordSystems_IAltCoordSystemPath.htm)         |
|                                                       |                                                                                                                        | interface also itself implements the                                             |
|                                                       |                                                                                                                        | [ILinkableTransformation](T_Intergraph_CoordSystems_ILinkableTransformation.htm) |
|                                                       |                                                                                                                        | interface, it can use the transformation chain to transform between reference    |
|                                                       |                                                                                                                        | spaces defined by transformations on the two ends of the chain.                  |
|                                                       |                                                                                                                        | :::                                                                              |
+-------------------------------------------------------+------------------------------------------------------------------------------------------------------------------------+----------------------------------------------------------------------------------+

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
[IAltCoordSystemPath
Interface](T_Intergraph_CoordSystems_IAltCoordSystemPath.htm)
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
