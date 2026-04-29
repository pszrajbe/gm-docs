::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::: pageBody
::::::::: {#TopicContent .topicContent}
+-----------------------------------------------------------------------+
| # IAltCoordSystemPath Methods                                         |
+-----------------------------------------------------------------------+

[]{.introStyle}

The
[IAltCoordSystemPath](T_Intergraph_CoordSystems_IAltCoordSystemPath.htm)
type exposes the following members.

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID0RBToggle
.collapseToggle}Methods]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID0RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID0RB', event)"
tabindex="0"}
:::

::: {#ID0RBSection .collapsibleSection}
+-------------------------------------------------+----------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------+
|                                                 | Name                                                                                                           | Description                                                                                                             |
+=================================================+================================================================================================================+=========================================================================================================================+
| ![Public                                        | [AddChainLink](M_Intergraph_CoordSystems_IAltCoordSystemPath_AddChainLink.htm)                                 | ::: summary                                                                                                             |
| method](../icons/pubmethod.gif "Public method") |                                                                                                                | Adds an existing linkable transformation to the                                                                         |
|                                                 |                                                                                                                | [TransformationChain](P_Intergraph_CoordSystems_IAltCoordSystemPath_TransformationChain.htm), which represents an       |
|                                                 |                                                                                                                | ordered list (or chain) of transformations.                                                                             |
|                                                 |                                                                                                                |                                                                                                                         |
|                                                 |                                                                                                                | This method may also strengthen the chain when adding the transformation link to the chain. Strengthening is the        |
|                                                 |                                                                                                                | automatic addition of one or more datum transformations between two coordinate systems on different datums.             |
|                                                 |                                                                                                                | :::                                                                                                                     |
+-------------------------------------------------+----------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------+
| ![Public                                        | [CreateLinkableTransformation](M_Intergraph_CoordSystems_IAltCoordSystemPath_CreateLinkableTransformation.htm) | ::: summary                                                                                                             |
| method](../icons/pubmethod.gif "Public method") |                                                                                                                | Creates a transformation of a specified type, adds its                                                                  |
|                                                 |                                                                                                                | [ILinkableTransformation](T_Intergraph_CoordSystems_ILinkableTransformation.htm) interface to the                       |
|                                                 |                                                                                                                | [LinkableTransformationDictionary](P_Intergraph_CoordSystems_IAltCoordSystemPath_LinkableTransformationDictionary.htm), |
|                                                 |                                                                                                                | and returns its [ILinkableTransformation](T_Intergraph_CoordSystems_ILinkableTransformation.htm) interface to the       |
|                                                 |                                                                                                                | caller.                                                                                                                 |
|                                                 |                                                                                                                | :::                                                                                                                     |
+-------------------------------------------------+----------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------+
| ![Public                                        | [RefreshTransformationChain](M_Intergraph_CoordSystems_IAltCoordSystemPath_RefreshTransformationChain.htm)     | ::: summary                                                                                                             |
| method](../icons/pubmethod.gif "Public method") |                                                                                                                | Refreshes the [TransformationChain](P_Intergraph_CoordSystems_IAltCoordSystemPath_TransformationChain.htm) that was     |
|                                                 |                                                                                                                | previously built using one or more calls to [AddChainLink(ILinkableTransformation, Boolean,                             |
|                                                 |                                                                                                                | CSTransDirectionConstants)](M_Intergraph_CoordSystems_IAltCoordSystemPath_AddChainLink.htm).                            |
|                                                 |                                                                                                                | :::                                                                                                                     |
+-------------------------------------------------+----------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------+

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
