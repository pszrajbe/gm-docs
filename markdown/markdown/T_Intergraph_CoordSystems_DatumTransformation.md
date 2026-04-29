::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::::::::: {#TopicContent .topicContent}
+-----------------------------------------------------------------------+
| # DatumTransformation Class                                           |
+-----------------------------------------------------------------------+

[]{.introStyle}

::: summary
The [DatumTransformation]{.selflink} object implements the
[IDatumTransformation](T_Intergraph_CoordSystems_IDatumTransformation.htm)
interface to define a horizontal or vertical datum transformation model
and its parameters for the transformation of coordinates between
different horizontal or vertical datums. The object also implements the
[ILinkableTransformation](T_Intergraph_CoordSystems_ILinkableTransformation.htm)
interface, which may be used for point transformation, and the
[ICopyable[]{#LST2F1FD458_0}](T_Intergraph_CoordSystems_ICopyable_1.htm)

T[]{#LST2F1FD458_1}

interface. Additionally, the object has an empty
[IDisposable](https://docs.microsoft.com/dotnet/api/system.idisposable){target="_blank"}
interface implementation. That formerly active implementation will be
removed in a future release.
:::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID0RBToggle
.collapseToggle}Inheritance Hierarchy]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID0RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID0RB', event)"
tabindex="0"}
:::

::: {#ID0RBSection .collapsibleSection}
[System[]{#LST2F1FD458_2}](https://docs.microsoft.com/dotnet/api/system.object){target="_blank"}

Object\
  [Intergraph.CoordSystems[]{#LST2F1FD458_3}]{.selflink}

DatumTransformation\
:::

**Namespace:**
 [Intergraph.CoordSystems](N_Intergraph_CoordSystems.htm)\
**Assembly:**  Intergraph.CoordSystems (in Intergraph.CoordSystems.dll)
Version: 16.8

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Syntax]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

:::::::::::::::: {#ID2RBSection .collapsibleSection}
::::::::::::::: codeSnippetContainer
::::::: codeSnippetContainerTabs
::: {#ID1EDCA_tab1 .codeSnippetContainerTab}
[C#](#){onclick="javascript:ChangeTab('ID1EDCA','cs','1','4');return false;"}
:::

::: {#ID1EDCA_tab2 .codeSnippetContainerTab}
[VB](#){onclick="javascript:ChangeTab('ID1EDCA','vb','2','4');return false;"}
:::

::: {#ID1EDCA_tab3 .codeSnippetContainerTab}
[C++](#){onclick="javascript:ChangeTab('ID1EDCA','cpp','3','4');return false;"}
:::

::: {#ID1EDCA_tab4 .codeSnippetContainerTab}
[F#](#){onclick="javascript:ChangeTab('ID1EDCA','fs','4','4');return false;"}
:::
:::::::

::::::::: codeSnippetContainerCodeContainer
:::: codeSnippetToolBar
::: codeSnippetToolBarText
[Copy](# "Copy"){#ID1EDCA_copyCode .copyCodeSnippet
onclick="javascript:CopyToClipboard('ID1EDCA');return false;"}
:::
::::

::: {#ID1EDCA_code_Div1 .codeSnippetContainerCode style="display: block"}
``` {xml:space="preserve"}
public sealed class DatumTransformation : IDisposable, 
    IDatumTransformation, ILinkableTransformation, ICopyable<IDatumTransformation>
```
:::

::: {#ID1EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Public NotInheritable Class DatumTransformation
    Implements IDisposable, IDatumTransformation, ILinkableTransformation, ICopyable(Of IDatumTransformation)
```
:::

::: {#ID1EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
public ref class DatumTransformation sealed : IDisposable, 
    IDatumTransformation, ILinkableTransformation, ICopyable<IDatumTransformation^>
```
:::

::: {#ID1EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
[<SealedAttribute>]
type DatumTransformation =  
    class
        interface IDisposable
        interface IDatumTransformation
        interface ILinkableTransformation
        interface ICopyable<IDatumTransformation>
    end
```
:::
:::::::::
:::::::::::::::
::::::::::::::::

The [DatumTransformation]{.selflink} type exposes the following members.

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID3RBToggle
.collapseToggle}Constructors]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID3RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID3RB', event)"
tabindex="0"}
:::

::: {#ID3RBSection .collapsibleSection}
+-------------------------------------------------+--------------------------------------------------------------------------------+-----------------------+
|                                                 | Name                                                                           | Description           |
+=================================================+================================================================================+=======================+
| ![Public                                        | [DatumTransformation](M_Intergraph_CoordSystems_DatumTransformation__ctor.htm) | ::: summary           |
| method](../icons/pubmethod.gif "Public method") |                                                                                | Creates a new datum   |
|                                                 |                                                                                | transformation        |
|                                                 |                                                                                | object. The default   |
|                                                 |                                                                                | datums and datum      |
|                                                 |                                                                                | transformation model  |
|                                                 |                                                                                | are undefined.        |
|                                                 |                                                                                | :::                   |
+-------------------------------------------------+--------------------------------------------------------------------------------+-----------------------+

[Top](#PageHeader)
:::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID4RBToggle
.collapseToggle}Properties]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID4RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID4RB', event)"
tabindex="0"}
:::

::: {#ID4RBSection .collapsibleSection}
+-------------------------------------------------------+--------------------------------------------------------------------------------------------------------+----------------------------------------------------------------------------------------------------+
|                                                       | Name                                                                                                   | Description                                                                                        |
+=======================================================+========================================================================================================+====================================================================================================+
| ![Public                                              | [GeoidShiftGridFileName](P_Intergraph_CoordSystems_DatumTransformation_GeoidShiftGridFileName.htm)     | ::: summary                                                                                        |
| property](../icons/pubproperty.gif "Public property") |                                                                                                        | Sets or returns the file name for the geoid shift grid file. The file name has no path and         |
|                                                       |                                                                                                        | includes the file extension. This property is valid only if the                                    |
|                                                       |                                                                                                        | [ModelTypeValue](P_Intergraph_CoordSystems_IDatumTransformation_ModelTypeValue.htm) property has   |
|                                                       |                                                                                                        | the value [csdtGeneralGriddedGeoidShift]{.code}.                                                   |
|                                                       |                                                                                                        | :::                                                                                                |
+-------------------------------------------------------+--------------------------------------------------------------------------------------------------------+----------------------------------------------------------------------------------------------------+
| ![Public                                              | [GeoidShiftGridFormat](P_Intergraph_CoordSystems_DatumTransformation_GeoidShiftGridFormat.htm)         | ::: summary                                                                                        |
| property](../icons/pubproperty.gif "Public property") |                                                                                                        | Sets or returns the format used by the gridded geoid shift file defined by the                     |
|                                                       |                                                                                                        | [GeoidShiftGridFileName](P_Intergraph_CoordSystems_DatumTransformation_GeoidShiftGridFileName.htm) |
|                                                       |                                                                                                        | property. This property is valid only if the                                                       |
|                                                       |                                                                                                        | [ModelTypeValue](P_Intergraph_CoordSystems_IDatumTransformation_ModelTypeValue.htm) property has   |
|                                                       |                                                                                                        | the value [csdtGeneralGriddedGeoidShift]{.code}.                                                   |
|                                                       |                                                                                                        | :::                                                                                                |
+-------------------------------------------------------+--------------------------------------------------------------------------------------------------------+----------------------------------------------------------------------------------------------------+
| ![Public                                              | [MolodenskyBadekas](P_Intergraph_CoordSystems_DatumTransformation_MolodenskyBadekas.htm)               | ::: summary                                                                                        |
| property](../icons/pubproperty.gif "Public property") |                                                                                                        | Returns the [MolodenskyBadekas](T_Intergraph_CoordSystems_MolodenskyBadekas.htm) object used by    |
|                                                       |                                                                                                        | the given [DatumTransformation]{.selflink} object to define parameters specific to the             |
|                                                       |                                                                                                        | Molodensky-Badekas geodetic datum transformation model. This property is valid only if the         |
|                                                       |                                                                                                        | [ModelTypeValue](P_Intergraph_CoordSystems_IDatumTransformation_ModelTypeValue.htm) property has   |
|                                                       |                                                                                                        | the value [csdtMolodenskyBadekas]{.code}.                                                          |
|                                                       |                                                                                                        | :::                                                                                                |
+-------------------------------------------------------+--------------------------------------------------------------------------------------------------------+----------------------------------------------------------------------------------------------------+
| ![Public                                              | [NTv2ExplicitGridFileName](P_Intergraph_CoordSystems_DatumTransformation_NTv2ExplicitGridFileName.htm) | ::: summary                                                                                        |
| property](../icons/pubproperty.gif "Public property") |                                                                                                        | Sets or returns the NTv2 Explicit Grid File Name string. This string defines the name.extension of |
|                                                       |                                                                                                        | the binary grid file used by this DatumTransformation object using the Canadian National (NTv2)    |
|                                                       |                                                                                                        | algorithm. This property is valid only if the                                                      |
|                                                       |                                                                                                        | [ModelTypeValue](P_Intergraph_CoordSystems_IDatumTransformation_ModelTypeValue.htm) property has   |
|                                                       |                                                                                                        | the value [csdtCanadianNational]{.code}.                                                           |
|                                                       |                                                                                                        | :::                                                                                                |
+-------------------------------------------------------+--------------------------------------------------------------------------------------------------------+----------------------------------------------------------------------------------------------------+

[Top](#PageHeader)
:::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID5RBToggle
.collapseToggle}Explicit Interface Implementations]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID5RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID5RB', event)"
tabindex="0"}
:::

::: {#ID5RBSection .collapsibleSection}
+-----------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------+
|                                                                                         | Name                                                                                                                                                                          | Description                                                                                      |
+=========================================================================================+===============================================================================================================================================================================+==================================================================================================+
| ![Explicit interface                                                                    | [ICopyable[]{#LST2F1FD458_4}](M_Intergraph_CoordSystems_DatumTransformation_Intergraph_CoordSystems_ICopyable%7BIntergraph_CoordSystems_IDatumTransformation%7D_CopyInto.htm) | ::: summary                                                                                      |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                               | Copies the properties of the implementing object into another instance of the same type object.  |
| method](../icons/privmethod.gif "Private method")                                       | IDatumTransformation[]{#LST2F1FD458_5}                                                                                                                                        | The object receiving the copied characteristics must exist before calling the **CopyInto**       |
|                                                                                         |                                                                                                                                                                               | method.                                                                                          |
|                                                                                         | []{#LST2F1FD458_6}                                                                                                                                                            | :::                                                                                              |
|                                                                                         |                                                                                                                                                                               |                                                                                                  |
|                                                                                         | CopyInto                                                                                                                                                                      |                                                                                                  |
+-----------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IDatumTransformation[]{#LST2F1FD458_7}](P_Intergraph_CoordSystems_DatumTransformation_Intergraph_CoordSystems_IDatumTransformation_BursaWolf.htm)                            | ::: summary                                                                                      |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                               | Returns the [IBursaWolf](T_Intergraph_CoordSystems_IBursaWolf.htm) interface used by the given   |
| property](../icons/privproperty.gif "Private property")                                 | BursaWolf                                                                                                                                                                     | [IDatumTransformation](T_Intergraph_CoordSystems_IDatumTransformation.htm) interface to define   |
|                                                                                         |                                                                                                                                                                               | parameters specific to the Bursa-Wolf geodetic datum transformation model. This property is      |
|                                                                                         |                                                                                                                                                                               | valid only if the                                                                                |
|                                                                                         |                                                                                                                                                                               | [ModelTypeValue](P_Intergraph_CoordSystems_IDatumTransformation_ModelTypeValue.htm) property has |
|                                                                                         |                                                                                                                                                                               | the value [csdtBursaWolf]{.code}.                                                                |
|                                                                                         |                                                                                                                                                                               | :::                                                                                              |
+-----------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IDatumTransformation[]{#LST2F1FD458_8}](P_Intergraph_CoordSystems_DatumTransformation_Intergraph_CoordSystems_IDatumTransformation_ComplexPolynomial.htm)                    | ::: summary                                                                                      |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                               | Returns the [IComplexPolynomial](T_Intergraph_CoordSystems_IComplexPolynomial.htm) interface     |
| property](../icons/privproperty.gif "Private property")                                 | ComplexPolynomial                                                                                                                                                             | used by the given [IDatumTransformation](T_Intergraph_CoordSystems_IDatumTransformation.htm)     |
|                                                                                         |                                                                                                                                                                               | interface to define parameters specific to the Complex Polynomial geodetic datum transformation  |
|                                                                                         |                                                                                                                                                                               | model. This property is valid only if the                                                        |
|                                                                                         |                                                                                                                                                                               | [ModelTypeValue](P_Intergraph_CoordSystems_IDatumTransformation_ModelTypeValue.htm) property has |
|                                                                                         |                                                                                                                                                                               | the value [csdtComplexPolynomial]{.code}.                                                        |
|                                                                                         |                                                                                                                                                                               | :::                                                                                              |
+-----------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IDatumTransformation[]{#LST2F1FD458_9}](P_Intergraph_CoordSystems_DatumTransformation_Intergraph_CoordSystems_IDatumTransformation_DatumTransModelTypeStrings.htm)           | ::: summary                                                                                      |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                               | Returns a string collection that enumerates the list of names of the available datum             |
| property](../icons/privproperty.gif "Private property")                                 | DatumTransModelTypeStrings                                                                                                                                                    | transformation models. This enumeration is the set of possible values for the                    |
|                                                                                         |                                                                                                                                                                               | [ModelTypeString](P_Intergraph_CoordSystems_IDatumTransformation_ModelTypeString.htm) property.  |
|                                                                                         |                                                                                                                                                                               | :::                                                                                              |
+-----------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IDatumTransformation[]{#LST2F1FD458_10}](P_Intergraph_CoordSystems_DatumTransformation_Intergraph_CoordSystems_IDatumTransformation_Description.htm)                         | ::: summary                                                                                      |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                               | Sets or returns an information string that can be used to hold additional information for a      |
| property](../icons/privproperty.gif "Private property")                                 | Description                                                                                                                                                                   | particular datum transformation object with its unique parameters (the particular instance of    |
|                                                                                         |                                                                                                                                                                               | the class whose implementation of this interface has been called).                               |
|                                                                                         |                                                                                                                                                                               | :::                                                                                              |
+-----------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IDatumTransformation[]{#LST2F1FD458_11}](P_Intergraph_CoordSystems_DatumTransformation_Intergraph_CoordSystems_IDatumTransformation_Direction.htm)                           | ::: summary                                                                                      |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                               | Sets or returns the direction of the forward datum transformation equations with regard to space |
| property](../icons/privproperty.gif "Private property")                                 | Direction                                                                                                                                                                     | identification numbers. The property defines how the [DatumTransformation]{.selflink}\'s         |
|                                                                                         |                                                                                                                                                                               | [TransformPoint(CSPointConstants, Int32, CSPointConstants, Int32,                                |
|                                                                                         |                                                                                                                                                                               | Double[]{#LST2F1FD458_12}](M_Intergraph_CoordSystems_ILinkableTransformation_TransformPoint.htm) |
|                                                                                         |                                                                                                                                                                               |                                                                                                  |
|                                                                                         |                                                                                                                                                                               | , Double[]{#LST2F1FD458_13}                                                                      |
|                                                                                         |                                                                                                                                                                               |                                                                                                  |
|                                                                                         |                                                                                                                                                                               | , Double[]{#LST2F1FD458_14}                                                                      |
|                                                                                         |                                                                                                                                                                               |                                                                                                  |
|                                                                                         |                                                                                                                                                                               | ) and [TransformPoints(CSPointConstants, Int32, CSPointConstants, Int32,                         |
|                                                                                         |                                                                                                                                                                               | []{#LST2F1FD458_15}](M_Intergraph_CoordSystems_ILinkableTransformation_TransformPoints.htm)      |
|                                                                                         |                                                                                                                                                                               |                                                                                                  |
|                                                                                         |                                                                                                                                                                               | Double[]{#LST2F1FD458_16}                                                                        |
|                                                                                         |                                                                                                                                                                               |                                                                                                  |
|                                                                                         |                                                                                                                                                                               | []{#LST2F1FD458_17}                                                                              |
|                                                                                         |                                                                                                                                                                               |                                                                                                  |
|                                                                                         |                                                                                                                                                                               | ) methods interpret the relative order of the input and output space ID parameters given to      |
|                                                                                         |                                                                                                                                                                               | those methods: Whether the forward datum transformation equations transform from the lower space |
|                                                                                         |                                                                                                                                                                               | ID number to the higher space ID number or vice versa.                                           |
|                                                                                         |                                                                                                                                                                               | :::                                                                                              |
+-----------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IDatumTransformation[]{#LST2F1FD458_18}](P_Intergraph_CoordSystems_DatumTransformation_Intergraph_CoordSystems_IDatumTransformation_ForwardInputSpaceGeodeticDatumStr.htm)   | ::: summary                                                                                      |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                               | Sets or returns the forward input space horizontal geodetic datum using a character string from  |
| property](../icons/privproperty.gif "Private property")                                 | ForwardInputSpaceGeodeticDatumStr                                                                                                                                             | a list of standard (predefined) or named (configurable) geodetic datum character string names.   |
|                                                                                         |                                                                                                                                                                               | When transforming in the forward direction, this is the source geodetic datum.                   |
|                                                                                         |                                                                                                                                                                               | :::                                                                                              |
+-----------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IDatumTransformation[]{#LST2F1FD458_19}](P_Intergraph_CoordSystems_DatumTransformation_Intergraph_CoordSystems_IDatumTransformation_ForwardInputSpaceGeodeticDatumVal.htm)   | ::: summary                                                                                      |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                               | Sets or returns the forward input space horizontal geodetic datum using a predefined horizontal  |
| property](../icons/privproperty.gif "Private property")                                 | ForwardInputSpaceGeodeticDatumVal                                                                                                                                             | geodetic datum constant. When transforming in the forward direction, this is the source geodetic |
|                                                                                         |                                                                                                                                                                               | datum.                                                                                           |
|                                                                                         |                                                                                                                                                                               | :::                                                                                              |
+-----------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IDatumTransformation[]{#LST2F1FD458_20}](P_Intergraph_CoordSystems_DatumTransformation_Intergraph_CoordSystems_IDatumTransformation_ForwardInputSpaceVerticalDatumStr.htm)   | ::: summary                                                                                      |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                               | Sets or returns the forward input space vertical datum using a character string from a list of   |
| property](../icons/privproperty.gif "Private property")                                 | ForwardInputSpaceVerticalDatumStr                                                                                                                                             | standard (predefined) vertical datum character string names. When transforming in the forward    |
|                                                                                         |                                                                                                                                                                               | direction, this is the source vertical datum.                                                    |
|                                                                                         |                                                                                                                                                                               | :::                                                                                              |
+-----------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IDatumTransformation[]{#LST2F1FD458_21}](P_Intergraph_CoordSystems_DatumTransformation_Intergraph_CoordSystems_IDatumTransformation_ForwardInputSpaceVerticalDatumVal.htm)   | ::: summary                                                                                      |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                               | Sets or returns the forward input space vertical datum using a predefined vertical datum         |
| property](../icons/privproperty.gif "Private property")                                 | ForwardInputSpaceVerticalDatumVal                                                                                                                                             | constant. When transforming in the forward direction, this is the source vertical datum.         |
|                                                                                         |                                                                                                                                                                               | :::                                                                                              |
+-----------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IDatumTransformation[]{#LST2F1FD458_22}](P_Intergraph_CoordSystems_DatumTransformation_Intergraph_CoordSystems_IDatumTransformation_ForwardOutputSpaceGeodeticDatumStr.htm)  | ::: summary                                                                                      |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                               | Sets or returns the forward output space horizontal geodetic datum using a character string from |
| property](../icons/privproperty.gif "Private property")                                 | ForwardOutputSpaceGeodeticDatumStr                                                                                                                                            | a list of standard (predefined) or named (configurable) geodetic datum character string names.   |
|                                                                                         |                                                                                                                                                                               | When transforming in the forward direction this is the destination (target) geodetic datum.      |
|                                                                                         |                                                                                                                                                                               | :::                                                                                              |
+-----------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IDatumTransformation[]{#LST2F1FD458_23}](P_Intergraph_CoordSystems_DatumTransformation_Intergraph_CoordSystems_IDatumTransformation_ForwardOutputSpaceGeodeticDatumVal.htm)  | ::: summary                                                                                      |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                               | Sets or returns the forward output space horizontal geodetic datum using a predefined horizontal |
| property](../icons/privproperty.gif "Private property")                                 | ForwardOutputSpaceGeodeticDatumVal                                                                                                                                            | geodetic datum constant. When transforming in the forward direction this is the destination      |
|                                                                                         |                                                                                                                                                                               | (target) geodetic datum.                                                                         |
|                                                                                         |                                                                                                                                                                               | :::                                                                                              |
+-----------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IDatumTransformation[]{#LST2F1FD458_24}](P_Intergraph_CoordSystems_DatumTransformation_Intergraph_CoordSystems_IDatumTransformation_ForwardOutputSpaceVerticalDatumStr.htm)  | ::: summary                                                                                      |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                               | Sets or returns the forward output space vertical datum using a character string from a list of  |
| property](../icons/privproperty.gif "Private property")                                 | ForwardOutputSpaceVerticalDatumStr                                                                                                                                            | standard (predefined) vertical datum character string names. When transforming in the forward    |
|                                                                                         |                                                                                                                                                                               | direction this is the destination (target) vertical datum.                                       |
|                                                                                         |                                                                                                                                                                               | :::                                                                                              |
+-----------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IDatumTransformation[]{#LST2F1FD458_25}](P_Intergraph_CoordSystems_DatumTransformation_Intergraph_CoordSystems_IDatumTransformation_ForwardOutputSpaceVerticalDatumVal.htm)  | ::: summary                                                                                      |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                               | Sets or returns the forward output space vertical datum using a predefined vertical datum        |
| property](../icons/privproperty.gif "Private property")                                 | ForwardOutputSpaceVerticalDatumVal                                                                                                                                            | constant. When transforming in the forward direction, this is the destination (target) vertical  |
|                                                                                         |                                                                                                                                                                               | datum.                                                                                           |
|                                                                                         |                                                                                                                                                                               | :::                                                                                              |
+-----------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IDatumTransformation[]{#LST2F1FD458_26}](P_Intergraph_CoordSystems_DatumTransformation_Intergraph_CoordSystems_IDatumTransformation_GeodeticDatumStrings.htm)                | ::: summary                                                                                      |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                               | Returns a collection that enumerates the list of available geodetic datum names.                 |
| property](../icons/privproperty.gif "Private property")                                 | GeodeticDatumStrings                                                                                                                                                          | :::                                                                                              |
+-----------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IDatumTransformation[]{#LST2F1FD458_27}](P_Intergraph_CoordSystems_DatumTransformation_Intergraph_CoordSystems_IDatumTransformation_ModelTypeString.htm)                     | ::: summary                                                                                      |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                               | Sets or returns the datum transformation model using a character string from a standard list of  |
| property](../icons/privproperty.gif "Private property")                                 | ModelTypeString                                                                                                                                                               | datum transformation model character string names.                                               |
|                                                                                         |                                                                                                                                                                               | :::                                                                                              |
+-----------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IDatumTransformation[]{#LST2F1FD458_28}](P_Intergraph_CoordSystems_DatumTransformation_Intergraph_CoordSystems_IDatumTransformation_ModelTypeValue.htm)                      | ::: summary                                                                                      |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                               | Sets or returns the datum transformation model using a predefined model constant.                |
| property](../icons/privproperty.gif "Private property")                                 | ModelTypeValue                                                                                                                                                                | :::                                                                                              |
+-----------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IDatumTransformation[]{#LST2F1FD458_29}](P_Intergraph_CoordSystems_DatumTransformation_Intergraph_CoordSystems_IDatumTransformation_MultipleRegression.htm)                  | ::: summary                                                                                      |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                               | Returns the [IMultipleRegression](T_Intergraph_CoordSystems_IMultipleRegression.htm) interface   |
| property](../icons/privproperty.gif "Private property")                                 | MultipleRegression                                                                                                                                                            | used by the given [IDatumTransformation](T_Intergraph_CoordSystems_IDatumTransformation.htm)     |
|                                                                                         |                                                                                                                                                                               | interface to define parameters specific to the Multiple Regression geodetic datum transformation |
|                                                                                         |                                                                                                                                                                               | model. This property is valid only if the                                                        |
|                                                                                         |                                                                                                                                                                               | [ModelTypeValue](P_Intergraph_CoordSystems_IDatumTransformation_ModelTypeValue.htm) property has |
|                                                                                         |                                                                                                                                                                               | the value [csdtMultipleRegression]{.code}.                                                       |
|                                                                                         |                                                                                                                                                                               | :::                                                                                              |
+-----------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IDatumTransformation[]{#LST2F1FD458_30}](P_Intergraph_CoordSystems_DatumTransformation_Intergraph_CoordSystems_IDatumTransformation_Name.htm)                                | ::: summary                                                                                      |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                               | Sets or returns an information string that can be used to hold a name for a particular datum     |
| property](../icons/privproperty.gif "Private property")                                 | Name                                                                                                                                                                          | transformation object with its unique parameters (the particular instance of the class whose     |
|                                                                                         |                                                                                                                                                                               | implementation of this interface has been called).                                               |
|                                                                                         |                                                                                                                                                                               | :::                                                                                              |
+-----------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IDatumTransformation[]{#LST2F1FD458_31}](P_Intergraph_CoordSystems_DatumTransformation_Intergraph_CoordSystems_IDatumTransformation_SecondDegreePolynomial.htm)              | ::: summary                                                                                      |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                               | Returns the [ISecondDegreePolynomial](T_Intergraph_CoordSystems_ISecondDegreePolynomial.htm)     |
| property](../icons/privproperty.gif "Private property")                                 | SecondDegreePolynomial                                                                                                                                                        | interface used by the given                                                                      |
|                                                                                         |                                                                                                                                                                               | [IDatumTransformation](T_Intergraph_CoordSystems_IDatumTransformation.htm) interface to define   |
|                                                                                         |                                                                                                                                                                               | parameters specific to the Second Degree Polynomial geodetic datum transformation models. This   |
|                                                                                         |                                                                                                                                                                               | property is valid only if the                                                                    |
|                                                                                         |                                                                                                                                                                               | [ModelTypeValue](P_Intergraph_CoordSystems_IDatumTransformation_ModelTypeValue.htm) property has |
|                                                                                         |                                                                                                                                                                               | the value [csdt2ndDegConformalPolynomial]{.code} or [csdt2ndDegGeneralPolynomial]{.code}.        |
|                                                                                         |                                                                                                                                                                               | :::                                                                                              |
+-----------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IDatumTransformation[]{#LST2F1FD458_32}](P_Intergraph_CoordSystems_DatumTransformation_Intergraph_CoordSystems_IDatumTransformation_StandardMolodensky.htm)                  | ::: summary                                                                                      |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                               | Returns the [IStandardMolodensky](T_Intergraph_CoordSystems_IStandardMolodensky.htm) interface   |
| property](../icons/privproperty.gif "Private property")                                 | StandardMolodensky                                                                                                                                                            | used by the given [IDatumTransformation](T_Intergraph_CoordSystems_IDatumTransformation.htm)     |
|                                                                                         |                                                                                                                                                                               | interface to define parameters specific to the Standard Molodensky geodetic datum transformation |
|                                                                                         |                                                                                                                                                                               | model. This property is valid only if the                                                        |
|                                                                                         |                                                                                                                                                                               | [ModelTypeValue](P_Intergraph_CoordSystems_IDatumTransformation_ModelTypeValue.htm) property has |
|                                                                                         |                                                                                                                                                                               | the value [csdtStandardMolodensky]{.code}.                                                       |
|                                                                                         |                                                                                                                                                                               | :::                                                                                              |
+-----------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IDatumTransformation[]{#LST2F1FD458_33}](P_Intergraph_CoordSystems_DatumTransformation_Intergraph_CoordSystems_IDatumTransformation_UserSuppliedConfigurationParameters.htm) | ::: summary                                                                                      |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                               | Sets or returns the user-supplied transformation parameters string. This string defines the      |
| property](../icons/privproperty.gif "Private property")                                 | UserSuppliedConfigurationParameters                                                                                                                                           | ProgID of the user-supplied object that will be used to supply the datum transformation          |
|                                                                                         |                                                                                                                                                                               | functionality, along with any other parameters that are required to configure the user-supplied  |
|                                                                                         |                                                                                                                                                                               | object. This property is valid only if the                                                       |
|                                                                                         |                                                                                                                                                                               | [ModelTypeValue](P_Intergraph_CoordSystems_IDatumTransformation_ModelTypeValue.htm) property has |
|                                                                                         |                                                                                                                                                                               | the value [csdtUserSupplied]{.code}.                                                             |
|                                                                                         |                                                                                                                                                                               | :::                                                                                              |
+-----------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IDatumTransformation[]{#LST2F1FD458_34}](P_Intergraph_CoordSystems_DatumTransformation_Intergraph_CoordSystems_IDatumTransformation_VerticalDatumStrings.htm)                | ::: summary                                                                                      |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                               | Returns a collection that enumerates the list of available vertical datum names.                 |
| property](../icons/privproperty.gif "Private property")                                 | VerticalDatumStrings                                                                                                                                                          | :::                                                                                              |
+-----------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [ILinkableTransformation[]{#LST2F1FD458_35}](M_Intergraph_CoordSystems_DatumTransformation_Intergraph_CoordSystems_ILinkableTransformation_IsTransformationValid.htm)         | ::: summary                                                                                      |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                               | Validates whether a proposed transformation can be performed by the given interface              |
| method](../icons/privmethod.gif "Private method")                                       | IsTransformationValid                                                                                                                                                         | implementation. If the transformation is possible, this method returns [true]{.code}; otherwise  |
|                                                                                         |                                                                                                                                                                               | it returns [false]{.code}.                                                                       |
|                                                                                         |                                                                                                                                                                               | :::                                                                                              |
+-----------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [ILinkableTransformation[]{#LST2F1FD458_36}](M_Intergraph_CoordSystems_DatumTransformation_Intergraph_CoordSystems_ILinkableTransformation_TransformPoint.htm)                | ::: summary                                                                                      |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                               | Transforms a single point between different reference spaces according to the capabilities of    |
| method](../icons/privmethod.gif "Private method")                                       | TransformPoint                                                                                                                                                                | the given interface implementation and the method\'s parameters.                                 |
|                                                                                         |                                                                                                                                                                               | :::                                                                                              |
+-----------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [ILinkableTransformation[]{#LST2F1FD458_37}](M_Intergraph_CoordSystems_DatumTransformation_Intergraph_CoordSystems_ILinkableTransformation_TransformPoints.htm)               | ::: summary                                                                                      |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                               | Transforms coordinates between different reference spaces according to the capabilities of the   |
| method](../icons/privmethod.gif "Private method")                                       | TransformPoints                                                                                                                                                               | given interface implementation and the method\'s parameters.                                     |
|                                                                                         |                                                                                                                                                                               | :::                                                                                              |
+-----------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [ILinkableTransformation[]{#LST2F1FD458_38}](P_Intergraph_CoordSystems_DatumTransformation_Intergraph_CoordSystems_ILinkableTransformation_Type.htm)                          | ::: summary                                                                                      |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                               | Returns the type of transformations provided by the given implementation of the interface (for   |
| property](../icons/privproperty.gif "Private property")                                 | Type                                                                                                                                                                          | example, datum transformations, coordinate system transformations, least-squares-derived         |
|                                                                                         |                                                                                                                                                                               | transformations, etc.).                                                                          |
|                                                                                         |                                                                                                                                                                               | :::                                                                                              |
+-----------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------+

[Top](#PageHeader)
:::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID6RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID6RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID6RB', event)"
tabindex="0"}
:::

::: {#ID6RBSection .collapsibleSection}
When building a
[TransformationChain](P_Intergraph_CoordSystems_IAltCoordSystemPath_TransformationChain.htm)
within an implementation of the
[IAltCoordSystemPath](T_Intergraph_CoordSystems_IAltCoordSystemPath.htm)
interface, you can build one or more [DatumTransformation]{.selflink}
objects automatically. The algorithm for building datum transformations
automatically is controlled by the file *\\Config\\autodt.ini*. This
file is well-documented and can be modified to change the automatic
generation of datum transformations.
:::

::: {#seeAlsoSection .collapsibleAreaRegion}
[![](../icons/SectionExpanded.png){#ID7RBToggle .collapseToggle}See
Also]{.collapsibleRegionTitle onclick="SectionExpandCollapse('ID7RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID7RB', event)"
tabindex="0"}
:::

:::: {#ID7RBSection .collapsibleSection}
#### Reference {#reference .subHeading}

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::
::::
::::::::::::::::::::::::::::::::
:::::::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
