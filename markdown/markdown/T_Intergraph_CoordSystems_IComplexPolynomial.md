::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::: {#TopicContent .topicContent}
+-----------------------------------------------------------------------+
| # IComplexPolynomial Interface                                        |
+-----------------------------------------------------------------------+

[]{.introStyle}

::: summary
The [IComplexPolynomial]{.selflink} interface defines parameters for the
Complex Polynomial datum transformation model. The Complex Polynomial
model defines a combined grid/datum transformation between grid
coordinates of specific local coordinate systems and projection
coordinates of specific mapping coordinate systems.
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
public interface IComplexPolynomial
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Public Interface IComplexPolynomial
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
public interface class IComplexPolynomial
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
type IComplexPolynomial =  interface end
```
:::
:::::::::
:::::::::::::::
::::::::::::::::

The [IComplexPolynomial]{.selflink} type exposes the following members.

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Properties]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
+-------------------------------------------------------+-------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------+
|                                                       | Name                                                                                                        | Description                                                                         |
+=======================================================+=============================================================================================================+=====================================================================================+
| ![Public                                              | [ComplexPolyModelTypeStrings](P_Intergraph_CoordSystems_IComplexPolynomial_ComplexPolyModelTypeStrings.htm) | ::: summary                                                                         |
| property](../icons/pubproperty.gif "Public property") |                                                                                                             | Returns a string collection that enumerates the list of names of the available      |
|                                                       |                                                                                                             | complex polynomial models. This enumeration is the set of possible values for the   |
|                                                       |                                                                                                             | [ModelTypeString](P_Intergraph_CoordSystems_IComplexPolynomial_ModelTypeString.htm) |
|                                                       |                                                                                                             | property. The model names are based on the names of the specific local coordinate   |
|                                                       |                                                                                                             | system and the projection system which describe the coordinates being transformed.  |
|                                                       |                                                                                                             | :::                                                                                 |
+-------------------------------------------------------+-------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------+
| ![Public                                              | [ModelTypeString](P_Intergraph_CoordSystems_IComplexPolynomial_ModelTypeString.htm)                         | ::: summary                                                                         |
| property](../icons/pubproperty.gif "Public property") |                                                                                                             | Sets or returns the local coordinate system transformation model using a character  |
|                                                       |                                                                                                             | string from a standard list of local coordinate system transformation model         |
|                                                       |                                                                                                             | character string names.                                                             |
|                                                       |                                                                                                             | :::                                                                                 |
+-------------------------------------------------------+-------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------+
| ![Public                                              | [ModelTypeValue](P_Intergraph_CoordSystems_IComplexPolynomial_ModelTypeValue.htm)                           | ::: summary                                                                         |
| property](../icons/pubproperty.gif "Public property") |                                                                                                             | Sets or returns the local coordinate system transformation model using a predefined |
|                                                       |                                                                                                             | model constant.                                                                     |
|                                                       |                                                                                                             | :::                                                                                 |
+-------------------------------------------------------+-------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------+

[Top](#PageHeader)
:::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID3RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID3RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID3RB', event)"
tabindex="0"}
:::

::: {#ID3RBSection .collapsibleSection}
An [IComplexPolynomial]{.selflink} interface reference is always
obtained from the
[IDatumTransformation](T_Intergraph_CoordSystems_IDatumTransformation.htm)
interface\'s
[ComplexPolynomial](P_Intergraph_CoordSystems_IDatumTransformation_ComplexPolynomial.htm)
property.
:::

::: {#seeAlsoSection .collapsibleAreaRegion}
[![](../icons/SectionExpanded.png){#ID4RBToggle .collapseToggle}See
Also]{.collapsibleRegionTitle onclick="SectionExpandCollapse('ID4RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID4RB', event)"
tabindex="0"}
:::

:::: {#ID4RBSection .collapsibleSection}
#### Reference {#reference .subHeading}

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::
::::
::::::::::::::::::::::::::
:::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
