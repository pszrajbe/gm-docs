::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::: {#TopicContent .topicContent}
+-----------------------------------------------------------------------+
| # IObservation Interface                                              |
+-----------------------------------------------------------------------+

[]{.introStyle}

::: summary
The [IObservation]{.selflink} interface defines properties for managing
information about one pair of coordinate points used by the owning
[ILeastSquares](T_Intergraph_CoordSystems_ILeastSquares.htm) interface
to calculate or validate a transformation using a collection of such
point pairs.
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
public interface IObservation
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Public Interface IObservation
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
public interface class IObservation
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
type IObservation =  interface end
```
:::
:::::::::
:::::::::::::::
::::::::::::::::

The [IObservation]{.selflink} type exposes the following members.

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Properties]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+----------------------------------------------------------------------------------+
|                                                       | Name                                                                                        | Description                                                                      |
+=======================================================+=============================================================================================+==================================================================================+
| ![Public                                              | [AdjustedSystem1X](P_Intergraph_CoordSystems_IObservation_AdjustedSystem1X.htm)             | ::: summary                                                                      |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Returns the X coordinate of the system 1 observation point, as adjusted by the   |
|                                                       |                                                                                             | calculation of the transformation.                                               |
|                                                       |                                                                                             | :::                                                                              |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+----------------------------------------------------------------------------------+
| ![Public                                              | [AdjustedSystem1Y](P_Intergraph_CoordSystems_IObservation_AdjustedSystem1Y.htm)             | ::: summary                                                                      |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Returns the Y coordinate of the system 1 observation point, as adjusted by the   |
|                                                       |                                                                                             | calculation of the transformation.                                               |
|                                                       |                                                                                             | :::                                                                              |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+----------------------------------------------------------------------------------+
| ![Public                                              | [AdjustedSystem1Z](P_Intergraph_CoordSystems_IObservation_AdjustedSystem1Z.htm)             | ::: summary                                                                      |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Returns the Z coordinate of the system 1 observation point, as adjusted by the   |
|                                                       |                                                                                             | calculation of the transformation.                                               |
|                                                       |                                                                                             | :::                                                                              |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+----------------------------------------------------------------------------------+
| ![Public                                              | [AdjustedSystem2X](P_Intergraph_CoordSystems_IObservation_AdjustedSystem2X.htm)             | ::: summary                                                                      |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Returns the X coordinate of the system 2 observation point, as adjusted by the   |
|                                                       |                                                                                             | calculation of the transformation.                                               |
|                                                       |                                                                                             | :::                                                                              |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+----------------------------------------------------------------------------------+
| ![Public                                              | [AdjustedSystem2Y](P_Intergraph_CoordSystems_IObservation_AdjustedSystem2Y.htm)             | ::: summary                                                                      |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Returns the Y coordinate of the system 2 observation point, as adjusted by the   |
|                                                       |                                                                                             | calculation of the transformation.                                               |
|                                                       |                                                                                             | :::                                                                              |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+----------------------------------------------------------------------------------+
| ![Public                                              | [AdjustedSystem2Z](P_Intergraph_CoordSystems_IObservation_AdjustedSystem2Z.htm)             | ::: summary                                                                      |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Returns the Z coordinate of the system 2 observation point, as adjusted by the   |
|                                                       |                                                                                             | calculation of the transformation.                                               |
|                                                       |                                                                                             | :::                                                                              |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+----------------------------------------------------------------------------------+
| ![Public                                              | [Description](P_Intergraph_CoordSystems_IObservation_Description.htm)                       | ::: summary                                                                      |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Sets or returns an information string that may be used to hold additional        |
|                                                       |                                                                                             | information for a particular observation with its unique parameters (the         |
|                                                       |                                                                                             | particular instance of the class whose implementation of this interface has been |
|                                                       |                                                                                             | called).                                                                         |
|                                                       |                                                                                             | :::                                                                              |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+----------------------------------------------------------------------------------+
| ![Public                                              | [LinearModelResidual](P_Intergraph_CoordSystems_IObservation_LinearModelResidual.htm)       | ::: summary                                                                      |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Returns the                                                                      |
|                                                       |                                                                                             | [ILinearModelResidual](T_Intergraph_CoordSystems_ILinearModelResidual.htm)       |
|                                                       |                                                                                             | interface that returns residual information for the [IObservation]{.selflink} if |
|                                                       |                                                                                             | the model type of the owning                                                     |
|                                                       |                                                                                             | [ILeastSquares](T_Intergraph_CoordSystems_ILeastSquares.htm) interface is        |
|                                                       |                                                                                             | linear.                                                                          |
|                                                       |                                                                                             | :::                                                                              |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+----------------------------------------------------------------------------------+
| ![Public                                              | [Name](P_Intergraph_CoordSystems_IObservation_Name.htm)                                     | ::: summary                                                                      |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Sets or returns an information string that can be used to hold a name for a      |
|                                                       |                                                                                             | particular observation with its unique parameters (the particular instance of    |
|                                                       |                                                                                             | the class whose implementation of this interface has been called).               |
|                                                       |                                                                                             | :::                                                                              |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+----------------------------------------------------------------------------------+
| ![Public                                              | [NonlinearModelResidual](P_Intergraph_CoordSystems_IObservation_NonlinearModelResidual.htm) | ::: summary                                                                      |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Returns the                                                                      |
|                                                       |                                                                                             | [INonlinearModelResidual](T_Intergraph_CoordSystems_INonlinearModelResidual.htm) |
|                                                       |                                                                                             | interface that returns residual information for the [IObservation]{.selflink} if |
|                                                       |                                                                                             | the model type of the owning                                                     |
|                                                       |                                                                                             | [ILeastSquares](T_Intergraph_CoordSystems_ILeastSquares.htm) interface is        |
|                                                       |                                                                                             | nonlinear.                                                                       |
|                                                       |                                                                                             | :::                                                                              |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+----------------------------------------------------------------------------------+
| ![Public                                              | [System1StdDeviationX](P_Intergraph_CoordSystems_IObservation_System1StdDeviationX.htm)     | ::: summary                                                                      |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Sets or returns a standard deviation value for the observation's system 1 X      |
|                                                       |                                                                                             | coordinate. This value may be used to weight the system 1 observation for the    |
|                                                       |                                                                                             | purpose of calculating the least squares transformation.                         |
|                                                       |                                                                                             | :::                                                                              |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+----------------------------------------------------------------------------------+
| ![Public                                              | [System1StdDeviationY](P_Intergraph_CoordSystems_IObservation_System1StdDeviationY.htm)     | ::: summary                                                                      |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Sets or returns a standard deviation value for the observation's system 1 Y      |
|                                                       |                                                                                             | coordinate. This value may be used to weight the system 1 observation for the    |
|                                                       |                                                                                             | purpose of calculating the least squares transformation.                         |
|                                                       |                                                                                             | :::                                                                              |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+----------------------------------------------------------------------------------+
| ![Public                                              | [System1StdDeviationZ](P_Intergraph_CoordSystems_IObservation_System1StdDeviationZ.htm)     | ::: summary                                                                      |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Sets or returns a standard deviation value for the observation's system 1 Z      |
|                                                       |                                                                                             | coordinate. This value may be used to weight the system 1 observation for the    |
|                                                       |                                                                                             | purpose of calculating the least squares transformation.                         |
|                                                       |                                                                                             | :::                                                                              |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+----------------------------------------------------------------------------------+
| ![Public                                              | [System1X](P_Intergraph_CoordSystems_IObservation_System1X.htm)                             | ::: summary                                                                      |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Sets or returns the X coordinate for the system 1 component of the observation   |
|                                                       |                                                                                             | point pair.                                                                      |
|                                                       |                                                                                             | :::                                                                              |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+----------------------------------------------------------------------------------+
| ![Public                                              | [System1Y](P_Intergraph_CoordSystems_IObservation_System1Y.htm)                             | ::: summary                                                                      |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Sets or returns the Y coordinate for the system 1 component of the observation   |
|                                                       |                                                                                             | point pair.                                                                      |
|                                                       |                                                                                             | :::                                                                              |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+----------------------------------------------------------------------------------+
| ![Public                                              | [System1Z](P_Intergraph_CoordSystems_IObservation_System1Z.htm)                             | ::: summary                                                                      |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Sets or returns the Z coordinate for the system 1 component of the observation   |
|                                                       |                                                                                             | point pair.                                                                      |
|                                                       |                                                                                             | :::                                                                              |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+----------------------------------------------------------------------------------+
| ![Public                                              | [System2StdDeviationX](P_Intergraph_CoordSystems_IObservation_System2StdDeviationX.htm)     | ::: summary                                                                      |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Sets or returns a standard deviation value for the observation's system 2 X      |
|                                                       |                                                                                             | coordinate. This value may be used to weight the system 2 observation for the    |
|                                                       |                                                                                             | purpose of calculating the least squares transformation.                         |
|                                                       |                                                                                             | :::                                                                              |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+----------------------------------------------------------------------------------+
| ![Public                                              | [System2StdDeviationY](P_Intergraph_CoordSystems_IObservation_System2StdDeviationY.htm)     | ::: summary                                                                      |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Sets or returns a standard deviation value for the observation's system 2 Y      |
|                                                       |                                                                                             | coordinate. This value may be used to weight the system 2 observation for the    |
|                                                       |                                                                                             | purpose of calculating the least squares transformation.                         |
|                                                       |                                                                                             | :::                                                                              |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+----------------------------------------------------------------------------------+
| ![Public                                              | [System2StdDeviationZ](P_Intergraph_CoordSystems_IObservation_System2StdDeviationZ.htm)     | ::: summary                                                                      |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Sets or returns a standard deviation value for the observation's system 2 Z      |
|                                                       |                                                                                             | coordinate. This value may be used to weight the system 2 observation for the    |
|                                                       |                                                                                             | purpose of calculating the least squares transformation.                         |
|                                                       |                                                                                             | :::                                                                              |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+----------------------------------------------------------------------------------+
| ![Public                                              | [System2X](P_Intergraph_CoordSystems_IObservation_System2X.htm)                             | ::: summary                                                                      |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Sets or returns the X coordinate for the system 2 component of the observation   |
|                                                       |                                                                                             | point pair.                                                                      |
|                                                       |                                                                                             | :::                                                                              |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+----------------------------------------------------------------------------------+
| ![Public                                              | [System2Y](P_Intergraph_CoordSystems_IObservation_System2Y.htm)                             | ::: summary                                                                      |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Sets or returns the Y coordinate for the system 2 component of the observation   |
|                                                       |                                                                                             | point pair.                                                                      |
|                                                       |                                                                                             | :::                                                                              |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+----------------------------------------------------------------------------------+
| ![Public                                              | [System2Z](P_Intergraph_CoordSystems_IObservation_System2Z.htm)                             | ::: summary                                                                      |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Sets or returns the Z coordinate for the system 2 component of the observation   |
|                                                       |                                                                                             | point pair.                                                                      |
|                                                       |                                                                                             | :::                                                                              |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+----------------------------------------------------------------------------------+
| ![Public                                              | [Type](P_Intergraph_CoordSystems_IObservation_Type.htm)                                     | ::: summary                                                                      |
| property](../icons/pubproperty.gif "Public property") |                                                                                             | Sets or returns the option controlling whether the observation point pair        |
|                                                       |                                                                                             | represents a control point pair that is used by the owning                       |
|                                                       |                                                                                             | [ILeastSquares](T_Intergraph_CoordSystems_ILeastSquares.htm) interface to        |
|                                                       |                                                                                             | calculate the transformation, or a check point pair that may be used to validate |
|                                                       |                                                                                             | the transformation by the statistics regarding the point pair.                   |
|                                                       |                                                                                             | :::                                                                              |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------+----------------------------------------------------------------------------------+

[Top](#PageHeader)
:::

::: {#seeAlsoSection .collapsibleAreaRegion}
[![](../icons/SectionExpanded.png){#ID3RBToggle .collapseToggle}See
Also]{.collapsibleRegionTitle onclick="SectionExpandCollapse('ID3RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID3RB', event)"
tabindex="0"}
:::

:::: {#ID3RBSection .collapsibleSection}
#### Reference {#reference .subHeading}

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::
::::
::::::::::::::::::::::::
:::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
