::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::::: {#TopicContent .topicContent}
+-----------------------------------------------------------------------+
| # IAltCoordSystemPath Interface                                       |
+-----------------------------------------------------------------------+

[]{.introStyle}

::: summary
The [IAltCoordSystemPath]{.selflink} interface provides properties and
methods for defining a transformation path between the
[BaseCoordSystem](P_Intergraph_CoordSystems_ICoordSystemsMgr_BaseCoordSystem.htm)
of the
[ICoordSystemsMgr](T_Intergraph_CoordSystems_ICoordSystemsMgr.htm) which
controls and references the path and some alternate coordinate system
with its set of reference spaces.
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
public interface IAltCoordSystemPath
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Public Interface IAltCoordSystemPath
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
public interface class IAltCoordSystemPath
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
type IAltCoordSystemPath =  interface end
```
:::
:::::::::
:::::::::::::::
::::::::::::::::

The [IAltCoordSystemPath]{.selflink} type exposes the following members.

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Properties]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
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
|                                                       |                                                                                                                        | object that implements this [IAltCoordSystemPath]{.selflink} interface also      |
|                                                       |                                                                                                                        | itself implements the                                                            |
|                                                       |                                                                                                                        | [ILinkableTransformation](T_Intergraph_CoordSystems_ILinkableTransformation.htm) |
|                                                       |                                                                                                                        | interface, it can use the transformation chain to transform between reference    |
|                                                       |                                                                                                                        | spaces defined by transformations on the two ends of the chain.                  |
|                                                       |                                                                                                                        | :::                                                                              |
+-------------------------------------------------------+------------------------------------------------------------------------------------------------------------------------+----------------------------------------------------------------------------------+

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

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID4RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID4RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID4RB', event)"
tabindex="0"}
:::

::: {#ID4RBSection .collapsibleSection}
The [IAltCoordSystemPath]{.selflink} interface manages the naming and
persistence of transformations through its
[LinkableTransformationDictionary](P_Intergraph_CoordSystems_IAltCoordSystemPath_LinkableTransformationDictionary.htm).
Elements of that dictionary represent transformations capable of being
chained together into a transformation path. The actual transformation
path is managed through the interface\'s
[TransformationChain](P_Intergraph_CoordSystems_IAltCoordSystemPath_TransformationChain.htm).
:::

::: {#seeAlsoSection .collapsibleAreaRegion}
[![](../icons/SectionExpanded.png){#ID5RBToggle .collapseToggle}See
Also]{.collapsibleRegionTitle onclick="SectionExpandCollapse('ID5RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID5RB', event)"
tabindex="0"}
:::

:::: {#ID5RBSection .collapsibleSection}
#### Reference {#reference .subHeading}

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::
::::
::::::::::::::::::::::::::::
:::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
