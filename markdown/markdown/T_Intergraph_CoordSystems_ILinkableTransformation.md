::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::::: {#TopicContent .topicContent}
+-----------------------------------------------------------------------+
| # ILinkableTransformation Interface                                   |
+-----------------------------------------------------------------------+

[]{.introStyle}

::: summary
The [ILinkableTransformation]{.selflink} interface defines methods for
transforming one or more points between different reference spaces.
These transformations are capable of being linked together into a chain
of transformations, in order to accomplish more complex transformations.
This interface also defines a property that returns the type of
transformations provided by the given implementation of the interface
(for example, datum transformations, coordinate system transformations,
least-squares-derived transformations, etc.).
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
public interface ILinkableTransformation
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Public Interface ILinkableTransformation
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
public interface class ILinkableTransformation
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
type ILinkableTransformation =  interface end
```
:::
:::::::::
:::::::::::::::
::::::::::::::::

The [ILinkableTransformation]{.selflink} type exposes the following
members.

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Properties]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
+-------------------------------------------------------+--------------------------------------------------------------------+-----------------------+
|                                                       | Name                                                               | Description           |
+=======================================================+====================================================================+=======================+
| ![Public                                              | [Type](P_Intergraph_CoordSystems_ILinkableTransformation_Type.htm) | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                    | Returns the type of   |
|                                                       |                                                                    | transformations       |
|                                                       |                                                                    | provided by the given |
|                                                       |                                                                    | implementation of the |
|                                                       |                                                                    | interface (for        |
|                                                       |                                                                    | example, datum        |
|                                                       |                                                                    | transformations,      |
|                                                       |                                                                    | coordinate system     |
|                                                       |                                                                    | transformations,      |
|                                                       |                                                                    | least-squares-derived |
|                                                       |                                                                    | transformations,      |
|                                                       |                                                                    | etc.).                |
|                                                       |                                                                    | :::                   |
+-------------------------------------------------------+--------------------------------------------------------------------+-----------------------+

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
+-------------------------------------------------+------------------------------------------------------------------------------------------------------+-----------------------+
|                                                 | Name                                                                                                 | Description           |
+=================================================+======================================================================================================+=======================+
| ![Public                                        | [IsTransformationValid](M_Intergraph_CoordSystems_ILinkableTransformation_IsTransformationValid.htm) | ::: summary           |
| method](../icons/pubmethod.gif "Public method") |                                                                                                      | Validates whether a   |
|                                                 |                                                                                                      | proposed              |
|                                                 |                                                                                                      | transformation can be |
|                                                 |                                                                                                      | performed by the      |
|                                                 |                                                                                                      | given interface       |
|                                                 |                                                                                                      | implementation. If    |
|                                                 |                                                                                                      | the transformation is |
|                                                 |                                                                                                      | possible, this method |
|                                                 |                                                                                                      | returns               |
|                                                 |                                                                                                      | [true]{.code};        |
|                                                 |                                                                                                      | otherwise it returns  |
|                                                 |                                                                                                      | [false]{.code}.       |
|                                                 |                                                                                                      | :::                   |
+-------------------------------------------------+------------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                        | [TransformPoint](M_Intergraph_CoordSystems_ILinkableTransformation_TransformPoint.htm)               | ::: summary           |
| method](../icons/pubmethod.gif "Public method") |                                                                                                      | Transforms a single   |
|                                                 |                                                                                                      | point between         |
|                                                 |                                                                                                      | different reference   |
|                                                 |                                                                                                      | spaces according to   |
|                                                 |                                                                                                      | the capabilities of   |
|                                                 |                                                                                                      | the given interface   |
|                                                 |                                                                                                      | implementation and    |
|                                                 |                                                                                                      | the method\'s         |
|                                                 |                                                                                                      | parameters.           |
|                                                 |                                                                                                      | :::                   |
+-------------------------------------------------+------------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                        | [TransformPoints](M_Intergraph_CoordSystems_ILinkableTransformation_TransformPoints.htm)             | ::: summary           |
| method](../icons/pubmethod.gif "Public method") |                                                                                                      | Transforms            |
|                                                 |                                                                                                      | coordinates between   |
|                                                 |                                                                                                      | different reference   |
|                                                 |                                                                                                      | spaces according to   |
|                                                 |                                                                                                      | the capabilities of   |
|                                                 |                                                                                                      | the given interface   |
|                                                 |                                                                                                      | implementation and    |
|                                                 |                                                                                                      | the method\'s         |
|                                                 |                                                                                                      | parameters.           |
|                                                 |                                                                                                      | :::                   |
+-------------------------------------------------+------------------------------------------------------------------------------------------------------+-----------------------+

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
A particular implementation of a set of objects using this interface may
choose to limit which types of transformations may be linked into a
chain or the ways in which they may be linked.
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
