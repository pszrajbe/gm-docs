::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::: {#TopicContent .topicContent}
+-----------------------------------------------------------------------+
| # IDatumTransformation Interface                                      |
+-----------------------------------------------------------------------+

[]{.introStyle}

::: summary
The [IDatumTransformation]{.selflink} interface defines a horizontal or
vertical datum transformation model and defines its parameters for the
transformation of coordinates between different horizontal or vertical
datums.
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
public interface IDatumTransformation
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Public Interface IDatumTransformation
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
public interface class IDatumTransformation
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
type IDatumTransformation =  interface end
```
:::
:::::::::
:::::::::::::::
::::::::::::::::

The [IDatumTransformation]{.selflink} type exposes the following
members.

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Properties]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
+-------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------+
|                                                       | Name                                                                                                                          | Description                                                                                     |
+=======================================================+===============================================================================================================================+=================================================================================================+
| ![Public                                              | [BursaWolf](P_Intergraph_CoordSystems_IDatumTransformation_BursaWolf.htm)                                                     | ::: summary                                                                                     |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                               | Returns the [IBursaWolf](T_Intergraph_CoordSystems_IBursaWolf.htm) interface used by the given  |
|                                                       |                                                                                                                               | [IDatumTransformation]{.selflink} interface to define parameters specific to the Bursa-Wolf     |
|                                                       |                                                                                                                               | geodetic datum transformation model. This property is valid only if the                         |
|                                                       |                                                                                                                               | [ModelTypeValue](P_Intergraph_CoordSystems_IDatumTransformation_ModelTypeValue.htm) property    |
|                                                       |                                                                                                                               | has the value [csdtBursaWolf]{.code}.                                                           |
|                                                       |                                                                                                                               | :::                                                                                             |
+-------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------+
| ![Public                                              | [ComplexPolynomial](P_Intergraph_CoordSystems_IDatumTransformation_ComplexPolynomial.htm)                                     | ::: summary                                                                                     |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                               | Returns the [IComplexPolynomial](T_Intergraph_CoordSystems_IComplexPolynomial.htm) interface    |
|                                                       |                                                                                                                               | used by the given [IDatumTransformation]{.selflink} interface to define parameters specific to  |
|                                                       |                                                                                                                               | the Complex Polynomial geodetic datum transformation model. This property is valid only if the  |
|                                                       |                                                                                                                               | [ModelTypeValue](P_Intergraph_CoordSystems_IDatumTransformation_ModelTypeValue.htm) property    |
|                                                       |                                                                                                                               | has the value [csdtComplexPolynomial]{.code}.                                                   |
|                                                       |                                                                                                                               | :::                                                                                             |
+-------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------+
| ![Public                                              | [DatumTransModelTypeStrings](P_Intergraph_CoordSystems_IDatumTransformation_DatumTransModelTypeStrings.htm)                   | ::: summary                                                                                     |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                               | Returns a string collection that enumerates the list of names of the available datum            |
|                                                       |                                                                                                                               | transformation models. This enumeration is the set of possible values for the                   |
|                                                       |                                                                                                                               | [ModelTypeString](P_Intergraph_CoordSystems_IDatumTransformation_ModelTypeString.htm) property. |
|                                                       |                                                                                                                               | :::                                                                                             |
+-------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------+
| ![Public                                              | [Description](P_Intergraph_CoordSystems_IDatumTransformation_Description.htm)                                                 | ::: summary                                                                                     |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                               | Sets or returns an information string that can be used to hold additional information for a     |
|                                                       |                                                                                                                               | particular datum transformation object with its unique parameters (the particular instance of   |
|                                                       |                                                                                                                               | the class whose implementation of this interface has been called).                              |
|                                                       |                                                                                                                               | :::                                                                                             |
+-------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------+
| ![Public                                              | [Direction](P_Intergraph_CoordSystems_IDatumTransformation_Direction.htm)                                                     | ::: summary                                                                                     |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                               | Sets or returns the direction of the forward datum transformation equations with regard to      |
|                                                       |                                                                                                                               | space identification numbers. The property defines how the                                      |
|                                                       |                                                                                                                               | [DatumTransformation](T_Intergraph_CoordSystems_DatumTransformation.htm)\'s                     |
|                                                       |                                                                                                                               | [TransformPoint(CSPointConstants, Int32, CSPointConstants, Int32,                               |
|                                                       |                                                                                                                               | Double[]{#LSTD0B06188_0}](M_Intergraph_CoordSystems_ILinkableTransformation_TransformPoint.htm) |
|                                                       |                                                                                                                               |                                                                                                 |
|                                                       |                                                                                                                               | , Double[]{#LSTD0B06188_1}                                                                      |
|                                                       |                                                                                                                               |                                                                                                 |
|                                                       |                                                                                                                               | , Double[]{#LSTD0B06188_2}                                                                      |
|                                                       |                                                                                                                               |                                                                                                 |
|                                                       |                                                                                                                               | ) and [TransformPoints(CSPointConstants, Int32, CSPointConstants, Int32,                        |
|                                                       |                                                                                                                               | []{#LSTD0B06188_3}](M_Intergraph_CoordSystems_ILinkableTransformation_TransformPoints.htm)      |
|                                                       |                                                                                                                               |                                                                                                 |
|                                                       |                                                                                                                               | Double[]{#LSTD0B06188_4}                                                                        |
|                                                       |                                                                                                                               |                                                                                                 |
|                                                       |                                                                                                                               | []{#LSTD0B06188_5}                                                                              |
|                                                       |                                                                                                                               |                                                                                                 |
|                                                       |                                                                                                                               | ) methods interpret the relative order of the input and output space ID parameters given to     |
|                                                       |                                                                                                                               | those methods: Whether the forward datum transformation equations transform from the lower      |
|                                                       |                                                                                                                               | space ID number to the higher space ID number or vice versa.                                    |
|                                                       |                                                                                                                               | :::                                                                                             |
+-------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------+
| ![Public                                              | [ForwardInputSpaceGeodeticDatumStr](P_Intergraph_CoordSystems_IDatumTransformation_ForwardInputSpaceGeodeticDatumStr.htm)     | ::: summary                                                                                     |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                               | Sets or returns the forward input space horizontal geodetic datum using a character string from |
|                                                       |                                                                                                                               | a list of standard (predefined) or named (configurable) geodetic datum character string names.  |
|                                                       |                                                                                                                               | When transforming in the forward direction, this is the source geodetic datum.                  |
|                                                       |                                                                                                                               | :::                                                                                             |
+-------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------+
| ![Public                                              | [ForwardInputSpaceGeodeticDatumVal](P_Intergraph_CoordSystems_IDatumTransformation_ForwardInputSpaceGeodeticDatumVal.htm)     | ::: summary                                                                                     |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                               | Sets or returns the forward input space horizontal geodetic datum using a predefined horizontal |
|                                                       |                                                                                                                               | geodetic datum constant. When transforming in the forward direction, this is the source         |
|                                                       |                                                                                                                               | geodetic datum.                                                                                 |
|                                                       |                                                                                                                               | :::                                                                                             |
+-------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------+
| ![Public                                              | [ForwardInputSpaceVerticalDatumStr](P_Intergraph_CoordSystems_IDatumTransformation_ForwardInputSpaceVerticalDatumStr.htm)     | ::: summary                                                                                     |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                               | Sets or returns the forward input space vertical datum using a character string from a list of  |
|                                                       |                                                                                                                               | standard (predefined) vertical datum character string names. When transforming in the forward   |
|                                                       |                                                                                                                               | direction, this is the source vertical datum.                                                   |
|                                                       |                                                                                                                               | :::                                                                                             |
+-------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------+
| ![Public                                              | [ForwardInputSpaceVerticalDatumVal](P_Intergraph_CoordSystems_IDatumTransformation_ForwardInputSpaceVerticalDatumVal.htm)     | ::: summary                                                                                     |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                               | Sets or returns the forward input space vertical datum using a predefined vertical datum        |
|                                                       |                                                                                                                               | constant. When transforming in the forward direction, this is the source vertical datum.        |
|                                                       |                                                                                                                               | :::                                                                                             |
+-------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------+
| ![Public                                              | [ForwardOutputSpaceGeodeticDatumStr](P_Intergraph_CoordSystems_IDatumTransformation_ForwardOutputSpaceGeodeticDatumStr.htm)   | ::: summary                                                                                     |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                               | Sets or returns the forward output space horizontal geodetic datum using a character string     |
|                                                       |                                                                                                                               | from a list of standard (predefined) or named (configurable) geodetic datum character string    |
|                                                       |                                                                                                                               | names. When transforming in the forward direction this is the destination (target) geodetic     |
|                                                       |                                                                                                                               | datum.                                                                                          |
|                                                       |                                                                                                                               | :::                                                                                             |
+-------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------+
| ![Public                                              | [ForwardOutputSpaceGeodeticDatumVal](P_Intergraph_CoordSystems_IDatumTransformation_ForwardOutputSpaceGeodeticDatumVal.htm)   | ::: summary                                                                                     |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                               | Sets or returns the forward output space horizontal geodetic datum using a predefined           |
|                                                       |                                                                                                                               | horizontal geodetic datum constant. When transforming in the forward direction this is the      |
|                                                       |                                                                                                                               | destination (target) geodetic datum.                                                            |
|                                                       |                                                                                                                               | :::                                                                                             |
+-------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------+
| ![Public                                              | [ForwardOutputSpaceVerticalDatumStr](P_Intergraph_CoordSystems_IDatumTransformation_ForwardOutputSpaceVerticalDatumStr.htm)   | ::: summary                                                                                     |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                               | Sets or returns the forward output space vertical datum using a character string from a list of |
|                                                       |                                                                                                                               | standard (predefined) vertical datum character string names. When transforming in the forward   |
|                                                       |                                                                                                                               | direction this is the destination (target) vertical datum.                                      |
|                                                       |                                                                                                                               | :::                                                                                             |
+-------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------+
| ![Public                                              | [ForwardOutputSpaceVerticalDatumVal](P_Intergraph_CoordSystems_IDatumTransformation_ForwardOutputSpaceVerticalDatumVal.htm)   | ::: summary                                                                                     |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                               | Sets or returns the forward output space vertical datum using a predefined vertical datum       |
|                                                       |                                                                                                                               | constant. When transforming in the forward direction, this is the destination (target) vertical |
|                                                       |                                                                                                                               | datum.                                                                                          |
|                                                       |                                                                                                                               | :::                                                                                             |
+-------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------+
| ![Public                                              | [GeodeticDatumStrings](P_Intergraph_CoordSystems_IDatumTransformation_GeodeticDatumStrings.htm)                               | ::: summary                                                                                     |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                               | Returns a collection that enumerates the list of available geodetic datum names.                |
|                                                       |                                                                                                                               | :::                                                                                             |
+-------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------+
| ![Public                                              | [ModelTypeString](P_Intergraph_CoordSystems_IDatumTransformation_ModelTypeString.htm)                                         | ::: summary                                                                                     |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                               | Sets or returns the datum transformation model using a character string from a standard list of |
|                                                       |                                                                                                                               | datum transformation model character string names.                                              |
|                                                       |                                                                                                                               | :::                                                                                             |
+-------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------+
| ![Public                                              | [ModelTypeValue](P_Intergraph_CoordSystems_IDatumTransformation_ModelTypeValue.htm)                                           | ::: summary                                                                                     |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                               | Sets or returns the datum transformation model using a predefined model constant.               |
|                                                       |                                                                                                                               | :::                                                                                             |
+-------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------+
| ![Public                                              | [MultipleRegression](P_Intergraph_CoordSystems_IDatumTransformation_MultipleRegression.htm)                                   | ::: summary                                                                                     |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                               | Returns the [IMultipleRegression](T_Intergraph_CoordSystems_IMultipleRegression.htm) interface  |
|                                                       |                                                                                                                               | used by the given [IDatumTransformation]{.selflink} interface to define parameters specific to  |
|                                                       |                                                                                                                               | the Multiple Regression geodetic datum transformation model. This property is valid only if the |
|                                                       |                                                                                                                               | [ModelTypeValue](P_Intergraph_CoordSystems_IDatumTransformation_ModelTypeValue.htm) property    |
|                                                       |                                                                                                                               | has the value [csdtMultipleRegression]{.code}.                                                  |
|                                                       |                                                                                                                               | :::                                                                                             |
+-------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------+
| ![Public                                              | [Name](P_Intergraph_CoordSystems_IDatumTransformation_Name.htm)                                                               | ::: summary                                                                                     |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                               | Sets or returns an information string that can be used to hold a name for a particular datum    |
|                                                       |                                                                                                                               | transformation object with its unique parameters (the particular instance of the class whose    |
|                                                       |                                                                                                                               | implementation of this interface has been called).                                              |
|                                                       |                                                                                                                               | :::                                                                                             |
+-------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------+
| ![Public                                              | [SecondDegreePolynomial](P_Intergraph_CoordSystems_IDatumTransformation_SecondDegreePolynomial.htm)                           | ::: summary                                                                                     |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                               | Returns the [ISecondDegreePolynomial](T_Intergraph_CoordSystems_ISecondDegreePolynomial.htm)    |
|                                                       |                                                                                                                               | interface used by the given [IDatumTransformation]{.selflink} interface to define parameters    |
|                                                       |                                                                                                                               | specific to the Second Degree Polynomial geodetic datum transformation models. This property is |
|                                                       |                                                                                                                               | valid only if the                                                                               |
|                                                       |                                                                                                                               | [ModelTypeValue](P_Intergraph_CoordSystems_IDatumTransformation_ModelTypeValue.htm) property    |
|                                                       |                                                                                                                               | has the value [csdt2ndDegConformalPolynomial]{.code} or [csdt2ndDegGeneralPolynomial]{.code}.   |
|                                                       |                                                                                                                               | :::                                                                                             |
+-------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------+
| ![Public                                              | [StandardMolodensky](P_Intergraph_CoordSystems_IDatumTransformation_StandardMolodensky.htm)                                   | ::: summary                                                                                     |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                               | Returns the [IStandardMolodensky](T_Intergraph_CoordSystems_IStandardMolodensky.htm) interface  |
|                                                       |                                                                                                                               | used by the given [IDatumTransformation]{.selflink} interface to define parameters specific to  |
|                                                       |                                                                                                                               | the Standard Molodensky geodetic datum transformation model. This property is valid only if the |
|                                                       |                                                                                                                               | [ModelTypeValue](P_Intergraph_CoordSystems_IDatumTransformation_ModelTypeValue.htm) property    |
|                                                       |                                                                                                                               | has the value [csdtStandardMolodensky]{.code}.                                                  |
|                                                       |                                                                                                                               | :::                                                                                             |
+-------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------+
| ![Public                                              | [UserSuppliedConfigurationParameters](P_Intergraph_CoordSystems_IDatumTransformation_UserSuppliedConfigurationParameters.htm) | ::: summary                                                                                     |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                               | Sets or returns the user-supplied transformation parameters string. This string defines the     |
|                                                       |                                                                                                                               | ProgID of the user-supplied object that will be used to supply the datum transformation         |
|                                                       |                                                                                                                               | functionality, along with any other parameters that are required to configure the user-supplied |
|                                                       |                                                                                                                               | object. This property is valid only if the                                                      |
|                                                       |                                                                                                                               | [ModelTypeValue](P_Intergraph_CoordSystems_IDatumTransformation_ModelTypeValue.htm) property    |
|                                                       |                                                                                                                               | has the value [csdtUserSupplied]{.code}.                                                        |
|                                                       |                                                                                                                               | :::                                                                                             |
+-------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------+
| ![Public                                              | [VerticalDatumStrings](P_Intergraph_CoordSystems_IDatumTransformation_VerticalDatumStrings.htm)                               | ::: summary                                                                                     |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                               | Returns a collection that enumerates the list of available vertical datum names.                |
|                                                       |                                                                                                                               | :::                                                                                             |
+-------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------+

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
Datum transformation implementations that support this
[IDatumTransformation]{.selflink} interface should also support the
[ILinkableTransformation](T_Intergraph_CoordSystems_ILinkableTransformation.htm)
interface for transforming coordinates using the transformation defined
by this interface.

When building a
[TransformationChain](P_Intergraph_CoordSystems_IAltCoordSystemPath_TransformationChain.htm)
within an implementation of the
[IAltCoordSystemPath](T_Intergraph_CoordSystems_IAltCoordSystemPath.htm)
interface, you can build one or more datum transformations
automatically. These automatically-created transformations support both
this [IDatumTransformation]{.selflink} interface and the
[ILinkableTransformation](T_Intergraph_CoordSystems_ILinkableTransformation.htm)
interface.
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
