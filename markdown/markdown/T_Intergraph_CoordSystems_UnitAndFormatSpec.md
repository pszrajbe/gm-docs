::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::::::::: {#TopicContent .topicContent}
+-----------------------------------------------------------------------+
| # UnitAndFormatSpec Class                                             |
+-----------------------------------------------------------------------+

[]{.introStyle}

::: summary
The [UnitAndFormatSpec]{.selflink} object implements the
[IUnitAndFormatSpec](T_Intergraph_CoordSystems_IUnitAndFormatSpec.htm)
interface to store units and formatting information, to format and parse
value and point strings, and to notify listeners of changes to its
properties. The object also implements the
[ICopyable[]{#LST2970E3D_0}](T_Intergraph_CoordSystems_ICopyable_1.htm)

T[]{#LST2970E3D_1}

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
[System[]{#LST2970E3D_2}](https://docs.microsoft.com/dotnet/api/system.object){target="_blank"}

Object\
  [Intergraph.CoordSystems[]{#LST2970E3D_3}]{.selflink}

UnitAndFormatSpec\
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
public sealed class UnitAndFormatSpec : IDisposable, 
    IUnitAndFormatSpec, ICopyable<IUnitAndFormatSpec>
```
:::

::: {#ID1EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Public NotInheritable Class UnitAndFormatSpec
    Implements IDisposable, IUnitAndFormatSpec, ICopyable(Of IUnitAndFormatSpec)
```
:::

::: {#ID1EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
public ref class UnitAndFormatSpec sealed : IDisposable, 
    IUnitAndFormatSpec, ICopyable<IUnitAndFormatSpec^>
```
:::

::: {#ID1EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
[<SealedAttribute>]
type UnitAndFormatSpec =  
    class
        interface IDisposable
        interface IUnitAndFormatSpec
        interface ICopyable<IUnitAndFormatSpec>
    end
```
:::
:::::::::
:::::::::::::::
::::::::::::::::

The [UnitAndFormatSpec]{.selflink} type exposes the following members.

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID3RBToggle
.collapseToggle}Constructors]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID3RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID3RB', event)"
tabindex="0"}
:::

::: {#ID3RBSection .collapsibleSection}
+-------------------------------------------------+-------------------------------------------------------------------------------------------------+--------------------------------+
|                                                 | Name                                                                                            | Description                    |
+=================================================+=================================================================================================+================================+
| ![Public                                        | [UnitAndFormatSpec[]{#LST2970E3D_4}](M_Intergraph_CoordSystems_UnitAndFormatSpec__ctor.htm)     | ::: summary                    |
| method](../icons/pubmethod.gif "Public method") |                                                                                                 | Creates a new unit and format  |
|                                                 |                                                                                                 | specification object.          |
|                                                 |                                                                                                 | :::                            |
+-------------------------------------------------+-------------------------------------------------------------------------------------------------+--------------------------------+
| ![Public                                        | [UnitAndFormatSpec(UnitAndFormatSpec)](M_Intergraph_CoordSystems_UnitAndFormatSpec__ctor_1.htm) | ::: summary                    |
| method](../icons/pubmethod.gif "Public method") |                                                                                                 | This constructor requiring an  |
|                                                 |                                                                                                 | interop object is public in    |
|                                                 |                                                                                                 | order for Intergraph           |
|                                                 |                                                                                                 | assemblies outside of the      |
|                                                 |                                                                                                 | Coordinate Systems deliverable |
|                                                 |                                                                                                 | to be able to construct a      |
|                                                 |                                                                                                 | [UnitAndFormatSpec]{.selflink} |
|                                                 |                                                                                                 | object within their own API    |
|                                                 |                                                                                                 | that may be built referencing  |
|                                                 |                                                                                                 | the Coordinate Systems interop |
|                                                 |                                                                                                 | assembly. Users who need to    |
|                                                 |                                                                                                 | create a stand-alone           |
|                                                 |                                                                                                 | [UnitAndFormatSpec]{.selflink} |
|                                                 |                                                                                                 | object should use the public   |
|                                                 |                                                                                                 | default constructor.           |
|                                                 |                                                                                                 | :::                            |
+-------------------------------------------------+-------------------------------------------------------------------------------------------------+--------------------------------+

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
+-------------------------------------------------------+------------------------------------------------------------------------------------------------------+--------------------------------+
|                                                       | Name                                                                                                 | Description                    |
+=======================================================+======================================================================================================+================================+
| ![Public                                              | [InteropUnitAndFormatSpec](P_Intergraph_CoordSystems_UnitAndFormatSpec_InteropUnitAndFormatSpec.htm) | ::: summary                    |
| property](../icons/pubproperty.gif "Public property") |                                                                                                      | This property returns the      |
|                                                       |                                                                                                      | internal interop               |
|                                                       |                                                                                                      | UnitAndFormatSpec used in this |
|                                                       |                                                                                                      | implementation, in order for   |
|                                                       |                                                                                                      | Intergraph assemblies outside  |
|                                                       |                                                                                                      | of the Coordinate Systems      |
|                                                       |                                                                                                      | deliverable to be able to pass |
|                                                       |                                                                                                      | a reference to the interop     |
|                                                       |                                                                                                      | UnitAndFormatSpec object       |
|                                                       |                                                                                                      | within their own API that may  |
|                                                       |                                                                                                      | be built referencing the       |
|                                                       |                                                                                                      | Coordinate Systems interop     |
|                                                       |                                                                                                      | assembly. These users will     |
|                                                       |                                                                                                      | need this property in the case |
|                                                       |                                                                                                      | where they are given a public  |
|                                                       |                                                                                                      | [UnitAndFormatSpec]{.selflink} |
|                                                       |                                                                                                      | object and need to use it in   |
|                                                       |                                                                                                      | the context of API that        |
|                                                       |                                                                                                      | requires the interop           |
|                                                       |                                                                                                      | UnitAndFormatSpec object.      |
|                                                       |                                                                                                      | :::                            |
+-------------------------------------------------------+------------------------------------------------------------------------------------------------------+--------------------------------+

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
+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------+------------------------------------------------------------------------+
|                                                                                         | Name                                                                                                                                                                     | Description                                                            |
+=========================================================================================+==========================================================================================================================================================================+========================================================================+
| ![Explicit interface                                                                    | [ICopyable[]{#LST2970E3D_5}](M_Intergraph_CoordSystems_UnitAndFormatSpec_Intergraph_CoordSystems_ICopyable%7BIntergraph_CoordSystems_IUnitAndFormatSpec%7D_CopyInto.htm) | ::: summary                                                            |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                          | Copies the properties of the implementing object into another instance |
| method](../icons/privmethod.gif "Private method")                                       | IUnitAndFormatSpec[]{#LST2970E3D_6}                                                                                                                                      | of the same type object. The object receiving the copied               |
|                                                                                         |                                                                                                                                                                          | characteristics must exist before calling the **CopyInto** method.     |
|                                                                                         | []{#LST2970E3D_7}                                                                                                                                                        | :::                                                                    |
|                                                                                         |                                                                                                                                                                          |                                                                        |
|                                                                                         | CopyInto                                                                                                                                                                 |                                                                        |
+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------+------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IUnitAndFormatSpec[]{#LST2970E3D_8}](P_Intergraph_CoordSystems_UnitAndFormatSpec_Intergraph_CoordSystems_IUnitAndFormatSpec_AnglePrecision.htm)                         | ::: summary                                                            |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                          | Sets or returns the default precision for displaying angles.           |
| property](../icons/privproperty.gif "Private property")                                 | AnglePrecision                                                                                                                                                           | :::                                                                    |
+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------+------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IUnitAndFormatSpec[]{#LST2970E3D_9}](P_Intergraph_CoordSystems_UnitAndFormatSpec_Intergraph_CoordSystems_IUnitAndFormatSpec_AngleUnit.htm)                              | ::: summary                                                            |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                          | Sets or returns the default unit string for entering and displaying    |
| property](../icons/privproperty.gif "Private property")                                 | AngleUnit                                                                                                                                                                | angles.                                                                |
|                                                                                         |                                                                                                                                                                          | :::                                                                    |
+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------+------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IUnitAndFormatSpec[]{#LST2970E3D_10}](P_Intergraph_CoordSystems_UnitAndFormatSpec_Intergraph_CoordSystems_IUnitAndFormatSpec_AreaPrecision.htm)                         | ::: summary                                                            |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                          | Sets or returns the default precision for displaying areas.            |
| property](../icons/privproperty.gif "Private property")                                 | AreaPrecision                                                                                                                                                            | :::                                                                    |
+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------+------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IUnitAndFormatSpec[]{#LST2970E3D_11}](P_Intergraph_CoordSystems_UnitAndFormatSpec_Intergraph_CoordSystems_IUnitAndFormatSpec_AreaUnit.htm)                              | ::: summary                                                            |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                          | Sets or returns the default unit string for entering and displaying    |
| property](../icons/privproperty.gif "Private property")                                 | AreaUnit                                                                                                                                                                 | areas.                                                                 |
|                                                                                         |                                                                                                                                                                          | :::                                                                    |
+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------+------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IUnitAndFormatSpec[]{#LST2970E3D_12}](P_Intergraph_CoordSystems_UnitAndFormatSpec_Intergraph_CoordSystems_IUnitAndFormatSpec_AzimuthDirection.htm)                      | ::: summary                                                            |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                          | Sets or returns the rotational direction (clockwise or                 |
| property](../icons/privproperty.gif "Private property")                                 | AzimuthDirection                                                                                                                                                         | counterclockwise) in which azimuths are reckoned.                      |
|                                                                                         |                                                                                                                                                                          | :::                                                                    |
+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------+------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IUnitAndFormatSpec[]{#LST2970E3D_13}](P_Intergraph_CoordSystems_UnitAndFormatSpec_Intergraph_CoordSystems_IUnitAndFormatSpec_AzimuthPrecision.htm)                      | ::: summary                                                            |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                          | Sets or returns the default precision for displaying azimuths.         |
| property](../icons/privproperty.gif "Private property")                                 | AzimuthPrecision                                                                                                                                                         | :::                                                                    |
+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------+------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IUnitAndFormatSpec[]{#LST2970E3D_14}](P_Intergraph_CoordSystems_UnitAndFormatSpec_Intergraph_CoordSystems_IUnitAndFormatSpec_AzimuthStart.htm)                          | ::: summary                                                            |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                          | Sets or returns the starting reference position (North, South, East,   |
| property](../icons/privproperty.gif "Private property")                                 | AzimuthStart                                                                                                                                                             | or West) for azimuths.                                                 |
|                                                                                         |                                                                                                                                                                          | :::                                                                    |
+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------+------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IUnitAndFormatSpec[]{#LST2970E3D_15}](P_Intergraph_CoordSystems_UnitAndFormatSpec_Intergraph_CoordSystems_IUnitAndFormatSpec_AzimuthUnit.htm)                           | ::: summary                                                            |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                          | Sets or returns the default unit string for entering and displaying    |
| property](../icons/privproperty.gif "Private property")                                 | AzimuthUnit                                                                                                                                                              | azimuths.                                                              |
|                                                                                         |                                                                                                                                                                          | :::                                                                    |
+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------+------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IUnitAndFormatSpec[]{#LST2970E3D_16}](P_Intergraph_CoordSystems_UnitAndFormatSpec_Intergraph_CoordSystems_IUnitAndFormatSpec_BearingPrecision.htm)                      | ::: summary                                                            |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                          | Sets or returns the default precision for displaying bearings.         |
| property](../icons/privproperty.gif "Private property")                                 | BearingPrecision                                                                                                                                                         | :::                                                                    |
+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------+------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IUnitAndFormatSpec[]{#LST2970E3D_17}](P_Intergraph_CoordSystems_UnitAndFormatSpec_Intergraph_CoordSystems_IUnitAndFormatSpec_BearingUnit.htm)                           | ::: summary                                                            |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                          | Sets or returns the default unit string for entering and displaying    |
| property](../icons/privproperty.gif "Private property")                                 | BearingUnit                                                                                                                                                              | bearings.                                                              |
|                                                                                         |                                                                                                                                                                          | :::                                                                    |
+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------+------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IUnitAndFormatSpec[]{#LST2970E3D_18}](E_Intergraph_CoordSystems_UnitAndFormatSpec_Intergraph_CoordSystems_IUnitAndFormatSpec_Change.htm)                                | ::: summary                                                            |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                          | The Change event fires when any of the properties defined by the       |
| event](../icons/privevent.gif "Private event")                                          | Change                                                                                                                                                                   | [IUnitAndFormatSpec](T_Intergraph_CoordSystems_IUnitAndFormatSpec.htm) |
|                                                                                         |                                                                                                                                                                          | interface are changed.                                                 |
|                                                                                         |                                                                                                                                                                          | :::                                                                    |
+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------+------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IUnitAndFormatSpec[]{#LST2970E3D_19}](P_Intergraph_CoordSystems_UnitAndFormatSpec_Intergraph_CoordSystems_IUnitAndFormatSpec_DistancePrecision.htm)                     | ::: summary                                                            |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                          | Sets or returns the default precision for displaying general           |
| property](../icons/privproperty.gif "Private property")                                 | DistancePrecision                                                                                                                                                        | distances.                                                             |
|                                                                                         |                                                                                                                                                                          | :::                                                                    |
+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------+------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IUnitAndFormatSpec[]{#LST2970E3D_20}](P_Intergraph_CoordSystems_UnitAndFormatSpec_Intergraph_CoordSystems_IUnitAndFormatSpec_DistanceUnit.htm)                          | ::: summary                                                            |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                          | Sets or returns the default unit string for entering and displaying    |
| property](../icons/privproperty.gif "Private property")                                 | DistanceUnit                                                                                                                                                             | general distances.                                                     |
|                                                                                         |                                                                                                                                                                          | :::                                                                    |
+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------+------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IUnitAndFormatSpec[]{#LST2970E3D_21}](M_Intergraph_CoordSystems_UnitAndFormatSpec_Intergraph_CoordSystems_IUnitAndFormatSpec_FormatPointString.htm)                     | ::: summary                                                            |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                          | Formats a specified point to produce a point string. This point string |
| method](../icons/privmethod.gif "Private method")                                       | FormatPointString                                                                                                                                                        | is expressed in the correct unit type(s) for the given point type.     |
|                                                                                         |                                                                                                                                                                          | :::                                                                    |
+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------+------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IUnitAndFormatSpec[]{#LST2970E3D_22}](M_Intergraph_CoordSystems_UnitAndFormatSpec_Intergraph_CoordSystems_IUnitAndFormatSpec_FormatValueString.htm)                     | ::: summary                                                            |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                          | Formats the given value to produce a value string. This value string   |
| method](../icons/privmethod.gif "Private method")                                       | FormatValueString                                                                                                                                                        | is expressed in the correct unit type for the given value type.        |
|                                                                                         |                                                                                                                                                                          | :::                                                                    |
+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------+------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IUnitAndFormatSpec[]{#LST2970E3D_23}](P_Intergraph_CoordSystems_UnitAndFormatSpec_Intergraph_CoordSystems_IUnitAndFormatSpec_GeocentricPrecision.htm)                   | ::: summary                                                            |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                          | Sets or returns the default precision for displaying geocentric X, Y,  |
| property](../icons/privproperty.gif "Private property")                                 | GeocentricPrecision                                                                                                                                                      | Z coordinates.                                                         |
|                                                                                         |                                                                                                                                                                          | :::                                                                    |
+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------+------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IUnitAndFormatSpec[]{#LST2970E3D_24}](P_Intergraph_CoordSystems_UnitAndFormatSpec_Intergraph_CoordSystems_IUnitAndFormatSpec_GeocentricUnit.htm)                        | ::: summary                                                            |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                          | Sets or returns the default unit string for entering and displaying    |
| property](../icons/privproperty.gif "Private property")                                 | GeocentricUnit                                                                                                                                                           | geocentric X, Y, and Z coordinates.                                    |
|                                                                                         |                                                                                                                                                                          | :::                                                                    |
+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------+------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IUnitAndFormatSpec[]{#LST2970E3D_25}](P_Intergraph_CoordSystems_UnitAndFormatSpec_Intergraph_CoordSystems_IUnitAndFormatSpec_GeogCoordOrder.htm)                        | ::: summary                                                            |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                          | Sets or returns the default order for entering and displaying          |
| property](../icons/privproperty.gif "Private property")                                 | GeogCoordOrder                                                                                                                                                           | geographic coordinates.                                                |
|                                                                                         |                                                                                                                                                                          | :::                                                                    |
+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------+------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IUnitAndFormatSpec[]{#LST2970E3D_26}](P_Intergraph_CoordSystems_UnitAndFormatSpec_Intergraph_CoordSystems_IUnitAndFormatSpec_GeogHemiOption.htm)                        | ::: summary                                                            |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                          | Sets or returns the geographic hemisphere option used in formatting    |
| property](../icons/privproperty.gif "Private property")                                 | GeogHemiOption                                                                                                                                                           | and parsing geographic values and point strings.                       |
|                                                                                         |                                                                                                                                                                          | :::                                                                    |
+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------+------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IUnitAndFormatSpec[]{#LST2970E3D_27}](P_Intergraph_CoordSystems_UnitAndFormatSpec_Intergraph_CoordSystems_IUnitAndFormatSpec_GeographicPrecision.htm)                   | ::: summary                                                            |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                          | Sets or returns the default precision for displaying geographic        |
| property](../icons/privproperty.gif "Private property")                                 | GeographicPrecision                                                                                                                                                      | longitude and latitude coordinates.                                    |
|                                                                                         |                                                                                                                                                                          | :::                                                                    |
+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------+------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IUnitAndFormatSpec[]{#LST2970E3D_28}](P_Intergraph_CoordSystems_UnitAndFormatSpec_Intergraph_CoordSystems_IUnitAndFormatSpec_GeographicUnit.htm)                        | ::: summary                                                            |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                          | Sets or returns the default unit string for entering and displaying    |
| property](../icons/privproperty.gif "Private property")                                 | GeographicUnit                                                                                                                                                           | geographic longitude and latitude coordinates.                         |
|                                                                                         |                                                                                                                                                                          | :::                                                                    |
+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------+------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IUnitAndFormatSpec[]{#LST2970E3D_29}](M_Intergraph_CoordSystems_UnitAndFormatSpec_Intergraph_CoordSystems_IUnitAndFormatSpec_GetPointDescription.htm)                   | ::: summary                                                            |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                          | Builds a point description string describing the units and format      |
| method](../icons/privmethod.gif "Private method")                                       | GetPointDescription                                                                                                                                                      | specification of a particular point type.                              |
|                                                                                         |                                                                                                                                                                          | :::                                                                    |
+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------+------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IUnitAndFormatSpec[]{#LST2970E3D_30}](P_Intergraph_CoordSystems_UnitAndFormatSpec_Intergraph_CoordSystems_IUnitAndFormatSpec_HeightDisplayOption.htm)                   | ::: summary                                                            |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                          | Sets or returns the option controlling whether to include heights when |
| property](../icons/privproperty.gif "Private property")                                 | HeightDisplayOption                                                                                                                                                      | formatting geographic and projection point strings for output.         |
|                                                                                         |                                                                                                                                                                          | :::                                                                    |
+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------+------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IUnitAndFormatSpec[]{#LST2970E3D_31}](P_Intergraph_CoordSystems_UnitAndFormatSpec_Intergraph_CoordSystems_IUnitAndFormatSpec_HeightPrecision.htm)                       | ::: summary                                                            |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                          | Sets or returns the default precision for entering and displaying      |
| property](../icons/privproperty.gif "Private property")                                 | HeightPrecision                                                                                                                                                          | heights. Heights include the third dimension for geographic            |
|                                                                                         |                                                                                                                                                                          | coordinates and projected coordinates, except Local Space Rectangular. |
|                                                                                         |                                                                                                                                                                          | :::                                                                    |
+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------+------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IUnitAndFormatSpec[]{#LST2970E3D_32}](P_Intergraph_CoordSystems_UnitAndFormatSpec_Intergraph_CoordSystems_IUnitAndFormatSpec_HeightUnit.htm)                            | ::: summary                                                            |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                          | Sets or returns the default unit string for entering and displaying    |
| property](../icons/privproperty.gif "Private property")                                 | HeightUnit                                                                                                                                                               | heights. Heights include the third dimension for geographic            |
|                                                                                         |                                                                                                                                                                          | coordinates and projected coordinates, except Local Space Rectangular. |
|                                                                                         |                                                                                                                                                                          | :::                                                                    |
+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------+------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IUnitAndFormatSpec[]{#LST2970E3D_33}](P_Intergraph_CoordSystems_UnitAndFormatSpec_Intergraph_CoordSystems_IUnitAndFormatSpec_MeasurementReferenceSpace.htm)             | ::: summary                                                            |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                          | Sets or returns the active reference space used for performing         |
| property](../icons/privproperty.gif "Private property")                                 | MeasurementReferenceSpace                                                                                                                                                | measurements.                                                          |
|                                                                                         |                                                                                                                                                                          | :::                                                                    |
+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------+------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IUnitAndFormatSpec[]{#LST2970E3D_34}](P_Intergraph_CoordSystems_UnitAndFormatSpec_Intergraph_CoordSystems_IUnitAndFormatSpec_PaperAreaPrecision.htm)                    | ::: summary                                                            |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                          | Sets or returns the default precision for displaying paper areas.      |
| property](../icons/privproperty.gif "Private property")                                 | PaperAreaPrecision                                                                                                                                                       | :::                                                                    |
+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------+------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IUnitAndFormatSpec[]{#LST2970E3D_35}](P_Intergraph_CoordSystems_UnitAndFormatSpec_Intergraph_CoordSystems_IUnitAndFormatSpec_PaperAreaUnit.htm)                         | ::: summary                                                            |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                          | Sets or returns the default unit string for entering and displaying    |
| property](../icons/privproperty.gif "Private property")                                 | PaperAreaUnit                                                                                                                                                            | paper areas.                                                           |
|                                                                                         |                                                                                                                                                                          | :::                                                                    |
+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------+------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IUnitAndFormatSpec[]{#LST2970E3D_36}](P_Intergraph_CoordSystems_UnitAndFormatSpec_Intergraph_CoordSystems_IUnitAndFormatSpec_PaperDistancePrecision.htm)                | ::: summary                                                            |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                          | Sets or returns the default precision for entering and displaying      |
| property](../icons/privproperty.gif "Private property")                                 | PaperDistancePrecision                                                                                                                                                   | paper distances.                                                       |
|                                                                                         |                                                                                                                                                                          | :::                                                                    |
+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------+------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IUnitAndFormatSpec[]{#LST2970E3D_37}](P_Intergraph_CoordSystems_UnitAndFormatSpec_Intergraph_CoordSystems_IUnitAndFormatSpec_PaperDistanceUnit.htm)                     | ::: summary                                                            |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                          | Sets or returns the default unit string for entering and displaying    |
| property](../icons/privproperty.gif "Private property")                                 | PaperDistanceUnit                                                                                                                                                        | paper distances.                                                       |
|                                                                                         |                                                                                                                                                                          | :::                                                                    |
+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------+------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IUnitAndFormatSpec[]{#LST2970E3D_38}](P_Intergraph_CoordSystems_UnitAndFormatSpec_Intergraph_CoordSystems_IUnitAndFormatSpec_PaperHeightPrecision.htm)                  | ::: summary                                                            |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                          | Sets or returns the default precision for displaying paper heights.    |
| property](../icons/privproperty.gif "Private property")                                 | PaperHeightPrecision                                                                                                                                                     | :::                                                                    |
+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------+------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IUnitAndFormatSpec[]{#LST2970E3D_39}](P_Intergraph_CoordSystems_UnitAndFormatSpec_Intergraph_CoordSystems_IUnitAndFormatSpec_PaperHeightUnit.htm)                       | ::: summary                                                            |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                          | Sets or returns the default unit string for entering and displaying    |
| property](../icons/privproperty.gif "Private property")                                 | PaperHeightUnit                                                                                                                                                          | paper heights.                                                         |
|                                                                                         |                                                                                                                                                                          | :::                                                                    |
+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------+------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IUnitAndFormatSpec[]{#LST2970E3D_40}](P_Intergraph_CoordSystems_UnitAndFormatSpec_Intergraph_CoordSystems_IUnitAndFormatSpec_PaperPrecision.htm)                        | ::: summary                                                            |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                          | Sets or returns the default precision for displaying paper X and Y     |
| property](../icons/privproperty.gif "Private property")                                 | PaperPrecision                                                                                                                                                           | coordinates.                                                           |
|                                                                                         |                                                                                                                                                                          | :::                                                                    |
+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------+------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IUnitAndFormatSpec[]{#LST2970E3D_41}](P_Intergraph_CoordSystems_UnitAndFormatSpec_Intergraph_CoordSystems_IUnitAndFormatSpec_PaperUnit.htm)                             | ::: summary                                                            |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                          | Sets or returns the default unit string for entering and displaying    |
| property](../icons/privproperty.gif "Private property")                                 | PaperUnit                                                                                                                                                                | paper X and Y coordinates.                                             |
|                                                                                         |                                                                                                                                                                          | :::                                                                    |
+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------+------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IUnitAndFormatSpec[]{#LST2970E3D_42}](M_Intergraph_CoordSystems_UnitAndFormatSpec_Intergraph_CoordSystems_IUnitAndFormatSpec_ParsePointString.htm)                      | ::: summary                                                            |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                          | Parses the given point string to produce a point in computational base |
| method](../icons/privmethod.gif "Private method")                                       | ParsePointString                                                                                                                                                         | units. This method assumes that the point string is expressed in the   |
|                                                                                         |                                                                                                                                                                          | correct unit type(s) for the given point type.                         |
|                                                                                         |                                                                                                                                                                          | :::                                                                    |
+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------+------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IUnitAndFormatSpec[]{#LST2970E3D_43}](M_Intergraph_CoordSystems_UnitAndFormatSpec_Intergraph_CoordSystems_IUnitAndFormatSpec_ParseValueString.htm)                      | ::: summary                                                            |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                          | Parses the given value string to produce a computational base value.   |
| method](../icons/privmethod.gif "Private method")                                       | ParseValueString                                                                                                                                                         | This method assumes that the value string is expressed in the correct  |
|                                                                                         |                                                                                                                                                                          | unit type for the type returned.                                       |
|                                                                                         |                                                                                                                                                                          | :::                                                                    |
+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------+------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IUnitAndFormatSpec[]{#LST2970E3D_44}](P_Intergraph_CoordSystems_UnitAndFormatSpec_Intergraph_CoordSystems_IUnitAndFormatSpec_ProjectionPrecision.htm)                   | ::: summary                                                            |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                          | Sets or returns the default precision for displaying projection X and  |
| property](../icons/privproperty.gif "Private property")                                 | ProjectionPrecision                                                                                                                                                      | Y coordinates.                                                         |
|                                                                                         |                                                                                                                                                                          | :::                                                                    |
+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------+------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IUnitAndFormatSpec[]{#LST2970E3D_45}](P_Intergraph_CoordSystems_UnitAndFormatSpec_Intergraph_CoordSystems_IUnitAndFormatSpec_ProjectionUnit.htm)                        | ::: summary                                                            |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                          | Sets or returns the default unit string for entering and displaying    |
| property](../icons/privproperty.gif "Private property")                                 | ProjectionUnit                                                                                                                                                           | projection X and Y coordinates.                                        |
|                                                                                         |                                                                                                                                                                          | :::                                                                    |
+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------+------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IUnitAndFormatSpec[]{#LST2970E3D_46}](P_Intergraph_CoordSystems_UnitAndFormatSpec_Intergraph_CoordSystems_IUnitAndFormatSpec_ProjQuadrantOption.htm)                    | ::: summary                                                            |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                          | Sets or returns the option controlling the directions and signs of the |
| property](../icons/privproperty.gif "Private property")                                 | ProjQuadrantOption                                                                                                                                                       | projection's X and Y axes used in formatting and parsing projected     |
|                                                                                         |                                                                                                                                                                          | coordinate value and point strings.                                    |
|                                                                                         |                                                                                                                                                                          | :::                                                                    |
+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------+------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IUnitAndFormatSpec[]{#LST2970E3D_47}](P_Intergraph_CoordSystems_UnitAndFormatSpec_Intergraph_CoordSystems_IUnitAndFormatSpec_TimePrecision.htm)                         | ::: summary                                                            |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                          | Sets or returns the default precision for displaying time.             |
| property](../icons/privproperty.gif "Private property")                                 | TimePrecision                                                                                                                                                            | :::                                                                    |
+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------+------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IUnitAndFormatSpec[]{#LST2970E3D_48}](P_Intergraph_CoordSystems_UnitAndFormatSpec_Intergraph_CoordSystems_IUnitAndFormatSpec_TimeUnit.htm)                              | ::: summary                                                            |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                          | Sets or returns the default unit string for entering and displaying    |
| property](../icons/privproperty.gif "Private property")                                 | TimeUnit                                                                                                                                                                 | time values.                                                           |
|                                                                                         |                                                                                                                                                                          | :::                                                                    |
+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------+------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IUnitAndFormatSpec[]{#LST2970E3D_49}](P_Intergraph_CoordSystems_UnitAndFormatSpec_Intergraph_CoordSystems_IUnitAndFormatSpec_VolumePrecision.htm)                       | ::: summary                                                            |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                          | Sets or returns the default precision for displaying volumes.          |
| property](../icons/privproperty.gif "Private property")                                 | VolumePrecision                                                                                                                                                          | :::                                                                    |
+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------+------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IUnitAndFormatSpec[]{#LST2970E3D_50}](P_Intergraph_CoordSystems_UnitAndFormatSpec_Intergraph_CoordSystems_IUnitAndFormatSpec_VolumeUnit.htm)                            | ::: summary                                                            |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                          | Sets or returns the default unit string for entering and displaying    |
| property](../icons/privproperty.gif "Private property")                                 | VolumeUnit                                                                                                                                                               | volumes.                                                               |
|                                                                                         |                                                                                                                                                                          | :::                                                                    |
+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------+------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IUnitAndFormatSpec[]{#LST2970E3D_51}](P_Intergraph_CoordSystems_UnitAndFormatSpec_Intergraph_CoordSystems_IUnitAndFormatSpec_ZHeightPrecision.htm)                      | ::: summary                                                            |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                          | Sets or returns the default precision for displaying Local Space       |
| property](../icons/privproperty.gif "Private property")                                 | ZHeightPrecision                                                                                                                                                         | Rectangular Z coordinates.                                             |
|                                                                                         |                                                                                                                                                                          | :::                                                                    |
+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------+------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IUnitAndFormatSpec[]{#LST2970E3D_52}](P_Intergraph_CoordSystems_UnitAndFormatSpec_Intergraph_CoordSystems_IUnitAndFormatSpec_ZHeightUnit.htm)                           | ::: summary                                                            |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                          | Sets or returns the default unit string for entering and displaying    |
| property](../icons/privproperty.gif "Private property")                                 | ZHeightUnit                                                                                                                                                              | Local Space Rectangular Z coordinates.                                 |
|                                                                                         |                                                                                                                                                                          | :::                                                                    |
+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------+------------------------------------------------------------------------+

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
A value string is a string representing a single quantity like distance,
area, or longitude. A point string is a string representing a set of two
or more coordinates representing a single point.

The methods for the
[IUnitAndFormatSpec](T_Intergraph_CoordSystems_IUnitAndFormatSpec.htm)
interface that format or parse strings use values without an appended
units alias. For example, if a projected point string value contains X,
Y, and height, it is presented as \"10, 20, 5\"; however, the selected
default units \"m, m, ft\" are not included in the string presentation.
Instead, separate properties contain the default units aliases for
projection coordinates and height values.

Point and value strings use a specific unit type and its associated
precision for parsing and formatting. Precision is the number of digits
displayed to the right of the decimal point. Additionally, other
parameters can affect the formatting and parsing of certain point and
value strings. For example, geographic coordinates use the geographic
order and hemisphere designation for formatting and parsing operations.
This functionality is used to support various units and formatting
needs, such as the specification of parameters for a projection
algorithm, or a coordinate readout in a particular reference space.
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
