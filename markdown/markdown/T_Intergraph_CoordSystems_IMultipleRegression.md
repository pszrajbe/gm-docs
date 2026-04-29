::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::: {#TopicContent .topicContent}
+-----------------------------------------------------------------------+
| # IMultipleRegression Interface                                       |
+-----------------------------------------------------------------------+

[]{.introStyle}

::: summary
The [IMultipleRegression]{.selflink} interface defines parameters for
the Multiple Regression datum transformation model. This model applies
predefined polynomials to geographic coordinates.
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
public interface IMultipleRegression
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Public Interface IMultipleRegression
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
public interface class IMultipleRegression
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
type IMultipleRegression =  interface end
```
:::
:::::::::
:::::::::::::::
::::::::::::::::

The [IMultipleRegression]{.selflink} type exposes the following members.

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Properties]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
+-------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------+
|                                                       | Name                                                                                                               | Description                                                                          |
+=======================================================+====================================================================================================================+======================================================================================+
| ![Public                                              | [ModelTypeString](P_Intergraph_CoordSystems_IMultipleRegression_ModelTypeString.htm)                               | ::: summary                                                                          |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                    | Sets or returns the multiple regression model using a character string from a        |
|                                                       |                                                                                                                    | standard list of model character string names.                                       |
|                                                       |                                                                                                                    | :::                                                                                  |
+-------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------+
| ![Public                                              | [ModelTypeValue](P_Intergraph_CoordSystems_IMultipleRegression_ModelTypeValue.htm)                                 | ::: summary                                                                          |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                    | Sets or returns the multiple regression model using a predefined model constant.     |
|                                                       |                                                                                                                    | :::                                                                                  |
+-------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------+
| ![Public                                              | [MultRegressionModelTypeStrings](P_Intergraph_CoordSystems_IMultipleRegression_MultRegressionModelTypeStrings.htm) | ::: summary                                                                          |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                    | Returns a string collection that enumerates the list of names of the available       |
|                                                       |                                                                                                                    | multiple regression model names. This enumeration is the set of possible values for  |
|                                                       |                                                                                                                    | the                                                                                  |
|                                                       |                                                                                                                    | [ModelTypeString](P_Intergraph_CoordSystems_IMultipleRegression_ModelTypeString.htm) |
|                                                       |                                                                                                                    | property.                                                                            |
|                                                       |                                                                                                                    | :::                                                                                  |
+-------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------+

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
The Multiple Regression model is used to convert data between local
datums and the WGS84 geodetic datum.

The Multiple Regression model always applies the selected polynomial
model to the longitude and latitude coordinates. When the forward input
and output vertical datums are both geometric a polynomial is applied to
height coordinates as well.

An [IMultipleRegression]{.selflink} interface reference is always
obtained from the
[IDatumTransformation](T_Intergraph_CoordSystems_IDatumTransformation.htm)
interface\'s
[MultipleRegression](P_Intergraph_CoordSystems_IDatumTransformation_MultipleRegression.htm)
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
