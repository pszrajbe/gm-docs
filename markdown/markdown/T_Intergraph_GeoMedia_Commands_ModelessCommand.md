::: {#PageHeader .pageHeader}
Intergraph GeoMedia Command Base Classes
:::

::::::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::::::: {#TopicContent .topicContent}
+-----------------------------------------------------------------------+
| # ModelessCommand Class                                               |
+-----------------------------------------------------------------------+

[]{.introStyle}

::: summary
An abstract base class for GeoMedia Modeless commands.
:::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID0RBToggle
.collapseToggle}Inheritance Hierarchy]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID0RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID0RB', event)"
tabindex="0"}
:::

::: {#ID0RBSection .collapsibleSection}
[System[]{#LSTAEAE31B5_0}]{.nolink}

Object\
  [Intergraph.GeoMedia.Commands[]{#LSTAEAE31B5_1}](T_Intergraph_GeoMedia_Commands_ModalCommand.htm)

ModalCommand\
    [Intergraph.GeoMedia.Commands[]{#LSTAEAE31B5_2}]{.selflink}

ModelessCommand\
:::

**Namespace:**
 [Intergraph.GeoMedia.Commands](N_Intergraph_GeoMedia_Commands.htm)\
**Assembly:**  Intergraph.GeoMedia.Commands (in
Intergraph.GeoMedia.Commands.dll) Version: 16.8

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Syntax]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

:::::::::::::: {#ID2RBSection .collapsibleSection}
::::::::::::: codeSnippetContainer
:::::: codeSnippetContainerTabs
::: {#ID1ECCA_tab1 .codeSnippetContainerTab}
[C#](#){onclick="javascript:ChangeTab('ID1ECCA','cs','1','3');return false;"}
:::

::: {#ID1ECCA_tab2 .codeSnippetContainerTab}
[VB](#){onclick="javascript:ChangeTab('ID1ECCA','vb','2','3');return false;"}
:::

::: {#ID1ECCA_tab3 .codeSnippetContainerTab}
[C++](#){onclick="javascript:ChangeTab('ID1ECCA','cpp','3','3');return false;"}
:::
::::::

:::::::: codeSnippetContainerCodeContainer
:::: codeSnippetToolBar
::: codeSnippetToolBarText
[Copy](# "Copy"){#ID1ECCA_copyCode .copyCodeSnippet
onclick="javascript:CopyToClipboard('ID1ECCA');return false;"}
:::
::::

::: {#ID1ECCA_code_Div1 .codeSnippetContainerCode style="display: block"}
``` {xml:space="preserve"}
public abstract class ModelessCommand : ModalCommand
```
:::

::: {#ID1ECCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Public MustInherit Class ModelessCommand
    Inherits ModalCommand
```
:::

::: {#ID1ECCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
public ref class ModelessCommand abstract : public ModalCommand
```
:::
::::::::
:::::::::::::
::::::::::::::

The [ModelessCommand]{.selflink} type exposes the following members.

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID3RBToggle
.collapseToggle}Constructors]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID3RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID3RB', event)"
tabindex="0"}
:::

::: {#ID3RBSection .collapsibleSection}
+-------------------------------------------------+-----------------------------------------------------------------------------+-----------------------+
|                                                 | Name                                                                        | Description           |
+=================================================+=============================================================================+=======================+
| ![Public                                        | [ModelessCommand](M_Intergraph_GeoMedia_Commands_ModelessCommand__ctor.htm) | ::: summary           |
| method](../icons/pubmethod.gif "Public method") |                                                                             | Initializes a new     |
|                                                 |                                                                             | instance of           |
|                                                 |                                                                             | ModelessCommand class |
|                                                 |                                                                             | :::                   |
+-------------------------------------------------+-----------------------------------------------------------------------------+-----------------------+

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
+-----------------------------------------------------------+---------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------+
|                                                           | Name                                                                                                          | Description                                                       |
+===========================================================+===============================================================================================================+===================================================================+
| ![Public                                                  | [AllowAutoPan](P_Intergraph_GeoMedia_Commands_ModelessCommand_AllowAutoPan.htm)                               | ::: summary                                                       |
| property](../icons/pubproperty.gif "Public property")     |                                                                                                               | Indicates whether the Modeless command should allow the GeoMedia  |
|                                                           |                                                                                                               | automatic panning function to operate.                            |
|                                                           |                                                                                                               | :::                                                               |
+-----------------------------------------------------------+---------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------+
| ![Public                                                  | [CursorType](P_Intergraph_GeoMedia_Commands_ModelessCommand_CursorType.htm)                                   | ::: summary                                                       |
| property](../icons/pubproperty.gif "Public property")     |                                                                                                               | Sets the cursor type that should be displayed in the GeoMedia map |
|                                                           |                                                                                                               | windows.                                                          |
|                                                           |                                                                                                               | :::                                                               |
+-----------------------------------------------------------+---------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------+
| ![Public                                                  | [DeactivateOnEscape](P_Intergraph_GeoMedia_Commands_ModelessCommand_DeactivateOnEscape.htm)                   | ::: summary                                                       |
| property](../icons/pubproperty.gif "Public property")     |                                                                                                               | Indicates whether the Modeless command should deactivate on       |
|                                                           |                                                                                                               | pressing the Escape key.                                          |
|                                                           |                                                                                                               | :::                                                               |
+-----------------------------------------------------------+---------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------+
| ![Public                                                  | [DeactivateOnRightClick](P_Intergraph_GeoMedia_Commands_ModelessCommand_DeactivateOnRightClick.htm)           | ::: summary                                                       |
| property](../icons/pubproperty.gif "Public property")     |                                                                                                               | Indicates whether the Modeless command should deactivate on       |
|                                                           |                                                                                                               | clicking the right mouse button.                                  |
|                                                           |                                                                                                               | :::                                                               |
+-----------------------------------------------------------+---------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------+
| ![Public                                                  | [DynamicsInActiveMapviewOnly](P_Intergraph_GeoMedia_Commands_ModelessCommand_DynamicsInActiveMapviewOnly.htm) | ::: summary                                                       |
| property](../icons/pubproperty.gif "Public property")     |                                                                                                               | Indicates whether the Modeless command should allow the GeoMedia  |
|                                                           |                                                                                                               | dynamics function to operate only in the active mapview.          |
|                                                           |                                                                                                               | :::                                                               |
+-----------------------------------------------------------+---------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------+
| ![Public                                                  | [DynamicsServices](P_Intergraph_GeoMedia_Commands_ModelessCommand_DynamicsServices.htm)                       | ::: summary                                                       |
| property](../icons/pubproperty.gif "Public property")     |                                                                                                               | The purpose of this list is to allow the Modeless base class to   |
|                                                           |                                                                                                               | manage the mapview related properties of the Digitize and Edit    |
|                                                           |                                                                                                               | Services for the user. This service will maintain when to add and |
|                                                           |                                                                                                               | remove mapview to service                                         |
|                                                           |                                                                                                               | :::                                                               |
+-----------------------------------------------------------+---------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------+
| ![Public                                                  | [GeoMediaWindowHandle](P_Intergraph_GeoMedia_Commands_ModalCommand_GeoMediaWindowHandle.htm)                  | ::: summary                                                       |
| property](../icons/pubproperty.gif "Public property")     |                                                                                                               | Wrapper object for GeoMedia Application\'s main HWnd              |
|                                                           |                                                                                                               | :::                                                               |
|                                                           |                                                                                                               |                                                                   |
|                                                           |                                                                                                               | (Inherited from                                                   |
|                                                           |                                                                                                               | [ModalCommand](T_Intergraph_GeoMedia_Commands_ModalCommand.htm).) |
+-----------------------------------------------------------+---------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------+
| ![Public                                                  | [GMApplication](P_Intergraph_GeoMedia_Commands_ModalCommand_GMApplication.htm)                                | ::: summary                                                       |
| property](../icons/pubproperty.gif "Public property")     |                                                                                                               | GMApplication property represents the GeoMedia Application object |
|                                                           |                                                                                                               | :::                                                               |
|                                                           |                                                                                                               |                                                                   |
|                                                           |                                                                                                               | (Inherited from                                                   |
|                                                           |                                                                                                               | [ModalCommand](T_Intergraph_GeoMedia_Commands_ModalCommand.htm).) |
+-----------------------------------------------------------+---------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------+
| ![Public                                                  | [GMApplicationEvents](P_Intergraph_GeoMedia_Commands_ModalCommand_GMApplicationEvents.htm)                    | ::: summary                                                       |
| property](../icons/pubproperty.gif "Public property")     |                                                                                                               | GMAppliactionEventPackage that sources GeoMedia Application       |
|                                                           |                                                                                                               | events that can be subscribed.                                    |
|                                                           |                                                                                                               | :::                                                               |
|                                                           |                                                                                                               |                                                                   |
|                                                           |                                                                                                               | (Inherited from                                                   |
|                                                           |                                                                                                               | [ModalCommand](T_Intergraph_GeoMedia_Commands_ModalCommand.htm).) |
+-----------------------------------------------------------+---------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------+
| ![Public                                                  | [IsDone](P_Intergraph_GeoMedia_Commands_ModalCommand_IsDone.htm)                                              | ::: summary                                                       |
| property](../icons/pubproperty.gif "Public property")     |                                                                                                               | Indicates if the command has finished processing or has been      |
|                                                           |                                                                                                               | deactivated                                                       |
|                                                           |                                                                                                               | :::                                                               |
|                                                           |                                                                                                               |                                                                   |
|                                                           |                                                                                                               | (Inherited from                                                   |
|                                                           |                                                                                                               | [ModalCommand](T_Intergraph_GeoMedia_Commands_ModalCommand.htm).) |
+-----------------------------------------------------------+---------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------+
| ![Protected                                               | [MapviewEvents](P_Intergraph_GeoMedia_Commands_ModelessCommand_MapviewEvents.htm)                             | ::: summary                                                       |
| property](../icons/protproperty.gif "Protected property") |                                                                                                               | Gets a reference to the [MapviewEvents]{.nolink} class for        |
|                                                           |                                                                                                               | listening to events occurring on the map view                     |
|                                                           |                                                                                                               | :::                                                               |
+-----------------------------------------------------------+---------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------+

[Top](#PageHeader)
:::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID5RBToggle
.collapseToggle}Methods]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID5RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID5RB', event)"
tabindex="0"}
:::

::: {#ID5RBSection .collapsibleSection}
+-----------------------------------------------------+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------+
|                                                     | Name                                                                                    | Description                                                                                      |
+=====================================================+=========================================================================================+==================================================================================================+
| ![Public                                            | [Activate](M_Intergraph_GeoMedia_Commands_ModelessCommand_Activate.htm)                 | ::: summary                                                                                      |
| method](../icons/pubmethod.gif "Public method")     |                                                                                         | This method is invoked when the command is being activated.                                      |
|                                                     |                                                                                         | :::                                                                                              |
|                                                     |                                                                                         |                                                                                                  |
|                                                     |                                                                                         | (Overrides                                                                                       |
|                                                     |                                                                                         | [ModalCommand[]{#LSTAEAE31B5_3}](M_Intergraph_GeoMedia_Commands_ModalCommand_Activate.htm)       |
|                                                     |                                                                                         |                                                                                                  |
|                                                     |                                                                                         | Activate[]{#LSTAEAE31B5_4}                                                                       |
|                                                     |                                                                                         |                                                                                                  |
|                                                     |                                                                                         | .)                                                                                               |
+-----------------------------------------------------+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------+
| ![Public                                            | [AddView](M_Intergraph_GeoMedia_Commands_ModelessCommand_AddView.htm)                   | ::: summary                                                                                      |
| method](../icons/pubmethod.gif "Public method")     |                                                                                         | This method is invoked to notify the command that a map window has been added to GeoMedia        |
|                                                     |                                                                                         | Application.                                                                                     |
|                                                     |                                                                                         | :::                                                                                              |
|                                                     |                                                                                         |                                                                                                  |
|                                                     |                                                                                         | (Overrides                                                                                       |
|                                                     |                                                                                         | [ModalCommand[]{#LSTAEAE31B5_5}](M_Intergraph_GeoMedia_Commands_ModalCommand_AddView.htm)        |
|                                                     |                                                                                         |                                                                                                  |
|                                                     |                                                                                         | AddView(MapWindow).)                                                                             |
+-----------------------------------------------------+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------+
| ![Public                                            | [BeginProgress](M_Intergraph_GeoMedia_Commands_ModalCommand_BeginProgress.htm)          | ::: summary                                                                                      |
| method](../icons/pubmethod.gif "Public method")     |                                                                                         | The BeginProgress method enables the progress bar display in GeoMedia Application window\'s      |
|                                                     |                                                                                         | progress bar panel.                                                                              |
|                                                     |                                                                                         | :::                                                                                              |
|                                                     |                                                                                         |                                                                                                  |
|                                                     |                                                                                         | (Inherited from [ModalCommand](T_Intergraph_GeoMedia_Commands_ModalCommand.htm).)                |
+-----------------------------------------------------+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------+
| ![Public                                            | [BeginWaitCursor](M_Intergraph_GeoMedia_Commands_ModalCommand_BeginWaitCursor.htm)      | ::: summary                                                                                      |
| method](../icons/pubmethod.gif "Public method")     |                                                                                         | The BeginWaitCursor method changes the cursor to the wait cursor when the GeoMedia Application   |
|                                                     |                                                                                         | window is active.                                                                                |
|                                                     |                                                                                         | :::                                                                                              |
|                                                     |                                                                                         |                                                                                                  |
|                                                     |                                                                                         | (Inherited from [ModalCommand](T_Intergraph_GeoMedia_Commands_ModalCommand.htm).)                |
+-----------------------------------------------------+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------+
| ![Public                                            | [CanActivate](M_Intergraph_GeoMedia_Commands_ModalCommand_CanActivate.htm)              | ::: summary                                                                                      |
| method](../icons/pubmethod.gif "Public method")     |                                                                                         | This method is invoked to check if the command can be activated given it\'s current state.       |
|                                                     |                                                                                         | :::                                                                                              |
|                                                     |                                                                                         |                                                                                                  |
|                                                     |                                                                                         | (Inherited from [ModalCommand](T_Intergraph_GeoMedia_Commands_ModalCommand.htm).)                |
+-----------------------------------------------------+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------+
| ![Public                                            | [CanDeactivate](M_Intergraph_GeoMedia_Commands_ModalCommand_CanDeactivate.htm)          | ::: summary                                                                                      |
| method](../icons/pubmethod.gif "Public method")     |                                                                                         | This method is invoked to check if the command can be deactivated given it\'s current state.     |
|                                                     |                                                                                         | :::                                                                                              |
|                                                     |                                                                                         |                                                                                                  |
|                                                     |                                                                                         | (Inherited from [ModalCommand](T_Intergraph_GeoMedia_Commands_ModalCommand.htm).)                |
+-----------------------------------------------------+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------+
| ![Public                                            | [CanEnable](M_Intergraph_GeoMedia_Commands_ModalCommand_CanEnable.htm)                  | ::: summary                                                                                      |
| method](../icons/pubmethod.gif "Public method")     |                                                                                         | This method is invoked to check if the command can be enabled.                                   |
|                                                     |                                                                                         | :::                                                                                              |
|                                                     |                                                                                         |                                                                                                  |
|                                                     |                                                                                         | (Inherited from [ModalCommand](T_Intergraph_GeoMedia_Commands_ModalCommand.htm).)                |
+-----------------------------------------------------+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------+
| ![Protected                                         | [CreateControl](M_Intergraph_GeoMedia_Commands_ModalCommand_CreateControl.htm)          | ::: summary                                                                                      |
| method](../icons/protmethod.gif "Protected method") |                                                                                         | The CreateControl method creates a dockable control by the specified ProgID, Caption and         |
|                                                     |                                                                                         | DockLocation with the DockRestrictionsm and appends it to dockable controls collection of the    |
|                                                     |                                                                                         | GeoMedia Application.                                                                            |
|                                                     |                                                                                         | :::                                                                                              |
|                                                     |                                                                                         |                                                                                                  |
|                                                     |                                                                                         | (Inherited from [ModalCommand](T_Intergraph_GeoMedia_Commands_ModalCommand.htm).)                |
+-----------------------------------------------------+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------+
| ![Public                                            | [Deactivate](M_Intergraph_GeoMedia_Commands_ModelessCommand_Deactivate.htm)             | ::: summary                                                                                      |
| method](../icons/pubmethod.gif "Public method")     |                                                                                         | This method is invoked when the command is being deactivated.                                    |
|                                                     |                                                                                         | :::                                                                                              |
|                                                     |                                                                                         |                                                                                                  |
|                                                     |                                                                                         | (Overrides                                                                                       |
|                                                     |                                                                                         | [ModalCommand[]{#LSTAEAE31B5_6}](M_Intergraph_GeoMedia_Commands_ModalCommand_Deactivate.htm)     |
|                                                     |                                                                                         |                                                                                                  |
|                                                     |                                                                                         | Deactivate[]{#LSTAEAE31B5_7}                                                                     |
|                                                     |                                                                                         |                                                                                                  |
|                                                     |                                                                                         | .)                                                                                               |
+-----------------------------------------------------+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------+
| ![Public                                            | [Dispose[]{#LSTAEAE31B5_8}](M_Intergraph_GeoMedia_Commands_ModalCommand_Dispose.htm)    | ::: summary                                                                                      |
| method](../icons/pubmethod.gif "Public method")     |                                                                                         | The Dispose method for the Modal command                                                         |
|                                                     |                                                                                         | :::                                                                                              |
|                                                     |                                                                                         |                                                                                                  |
|                                                     |                                                                                         | (Inherited from [ModalCommand](T_Intergraph_GeoMedia_Commands_ModalCommand.htm).)                |
+-----------------------------------------------------+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------+
| ![Protected                                         | [Dispose(Boolean)](M_Intergraph_GeoMedia_Commands_ModalCommand_Dispose_1.htm)           | ::: summary                                                                                      |
| method](../icons/protmethod.gif "Protected method") |                                                                                         | Performs freeing, releasing, or resetting unmanaged resources. Standard virtual overload for     |
|                                                     |                                                                                         | IDisposable pattern.                                                                             |
|                                                     |                                                                                         | :::                                                                                              |
|                                                     |                                                                                         |                                                                                                  |
|                                                     |                                                                                         | (Inherited from [ModalCommand](T_Intergraph_GeoMedia_Commands_ModalCommand.htm).)                |
+-----------------------------------------------------+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------+
| ![Public                                            | [EndProgress](M_Intergraph_GeoMedia_Commands_ModalCommand_EndProgress.htm)              | ::: summary                                                                                      |
| method](../icons/pubmethod.gif "Public method")     |                                                                                         | The EndProgress method disables the progress bar display in GeoMedia Application window\'s       |
|                                                     |                                                                                         | progress bar panel.                                                                              |
|                                                     |                                                                                         | :::                                                                                              |
|                                                     |                                                                                         |                                                                                                  |
|                                                     |                                                                                         | (Inherited from [ModalCommand](T_Intergraph_GeoMedia_Commands_ModalCommand.htm).)                |
+-----------------------------------------------------+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------+
| ![Public                                            | [EndWaitCursor](M_Intergraph_GeoMedia_Commands_ModalCommand_EndWaitCursor.htm)          | ::: summary                                                                                      |
| method](../icons/pubmethod.gif "Public method")     |                                                                                         | The EndWaitCursor method changes the cursor from the wait cursor to the previous cursor.         |
|                                                     |                                                                                         | :::                                                                                              |
|                                                     |                                                                                         |                                                                                                  |
|                                                     |                                                                                         | (Inherited from [ModalCommand](T_Intergraph_GeoMedia_Commands_ModalCommand.htm).)                |
+-----------------------------------------------------+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------+
| ![Public                                            | [Equals]{.nolink}                                                                       | ::: summary                                                                                      |
| method](../icons/pubmethod.gif "Public method")     |                                                                                         | Determines whether the specified object is equal to the current object.                          |
|                                                     |                                                                                         | :::                                                                                              |
|                                                     |                                                                                         |                                                                                                  |
|                                                     |                                                                                         | (Inherited from [Object]{.nolink}.)                                                              |
+-----------------------------------------------------+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------+
| ![Protected                                         | [Finalize](M_Intergraph_GeoMedia_Commands_ModalCommand_Finalize.htm)                    | ::: summary                                                                                      |
| method](../icons/protmethod.gif "Protected method") |                                                                                         | Finalizer for the Modal command                                                                  |
|                                                     |                                                                                         | :::                                                                                              |
|                                                     |                                                                                         |                                                                                                  |
|                                                     |                                                                                         | (Inherited from [ModalCommand](T_Intergraph_GeoMedia_Commands_ModalCommand.htm).)                |
+-----------------------------------------------------+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------+
| ![Public                                            | [GetHashCode]{.nolink}                                                                  | ::: summary                                                                                      |
| method](../icons/pubmethod.gif "Public method")     |                                                                                         | Serves as the default hash function.                                                             |
|                                                     |                                                                                         | :::                                                                                              |
|                                                     |                                                                                         |                                                                                                  |
|                                                     |                                                                                         | (Inherited from [Object]{.nolink}.)                                                              |
+-----------------------------------------------------+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------+
| ![Public                                            | [GetType]{.nolink}                                                                      | ::: summary                                                                                      |
| method](../icons/pubmethod.gif "Public method")     |                                                                                         | Gets the [Type]{.nolink} of the current instance.                                                |
|                                                     |                                                                                         | :::                                                                                              |
|                                                     |                                                                                         |                                                                                                  |
|                                                     |                                                                                         | (Inherited from [Object]{.nolink}.)                                                              |
+-----------------------------------------------------+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------+
| ![Public                                            | [Help](M_Intergraph_GeoMedia_Commands_ModalCommand_Help.htm)                            | ::: summary                                                                                      |
| method](../icons/pubmethod.gif "Public method")     |                                                                                         | This method is invoked to provide context specific help for the command.                         |
|                                                     |                                                                                         | :::                                                                                              |
|                                                     |                                                                                         |                                                                                                  |
|                                                     |                                                                                         | (Inherited from [ModalCommand](T_Intergraph_GeoMedia_Commands_ModalCommand.htm).)                |
+-----------------------------------------------------+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------+
| ![Protected                                         | [HideControl](M_Intergraph_GeoMedia_Commands_ModalCommand_HideControl.htm)              | ::: summary                                                                                      |
| method](../icons/protmethod.gif "Protected method") |                                                                                         | This method hides the dockable control specified during CreateControl method.                    |
|                                                     |                                                                                         | :::                                                                                              |
|                                                     |                                                                                         |                                                                                                  |
|                                                     |                                                                                         | (Inherited from [ModalCommand](T_Intergraph_GeoMedia_Commands_ModalCommand.htm).)                |
+-----------------------------------------------------+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------+
| ![Public                                            | [IgnoreEvents](M_Intergraph_GeoMedia_Commands_ModelessCommand_IgnoreEvents.htm)         | ::: summary                                                                                      |
| method](../icons/pubmethod.gif "Public method")     |                                                                                         | The IgnoreEvents is invoked to notify the command to halt processing events for the specified    |
|                                                     |                                                                                         | map window.                                                                                      |
|                                                     |                                                                                         | :::                                                                                              |
|                                                     |                                                                                         |                                                                                                  |
|                                                     |                                                                                         | (Overrides                                                                                       |
|                                                     |                                                                                         | [ModalCommand[]{#LSTAEAE31B5_9}](M_Intergraph_GeoMedia_Commands_ModalCommand_IgnoreEvents.htm)   |
|                                                     |                                                                                         |                                                                                                  |
|                                                     |                                                                                         | IgnoreEvents(MapWindow).)                                                                        |
+-----------------------------------------------------+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------+
| ![Public                                            | [Initialize](M_Intergraph_GeoMedia_Commands_ModelessCommand_Initialize.htm)             | ::: summary                                                                                      |
| method](../icons/pubmethod.gif "Public method")     |                                                                                         | Initialize method for the command class.                                                         |
|                                                     |                                                                                         | :::                                                                                              |
|                                                     |                                                                                         |                                                                                                  |
|                                                     |                                                                                         | (Overrides                                                                                       |
|                                                     |                                                                                         | [ModalCommand[]{#LSTAEAE31B5_10}](M_Intergraph_GeoMedia_Commands_ModalCommand_Initialize.htm)    |
|                                                     |                                                                                         |                                                                                                  |
|                                                     |                                                                                         | Initialize(Application, GMViewListeners).)                                                       |
+-----------------------------------------------------+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------+
| ![Protected                                         | [MemberwiseClone]{.nolink}                                                              | ::: summary                                                                                      |
| method](../icons/protmethod.gif "Protected method") |                                                                                         | Creates a shallow copy of the current [Object]{.nolink}.                                         |
|                                                     |                                                                                         | :::                                                                                              |
|                                                     |                                                                                         |                                                                                                  |
|                                                     |                                                                                         | (Inherited from [Object]{.nolink}.)                                                              |
+-----------------------------------------------------+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------+
| ![Public                                            | [NotifyEndModal](M_Intergraph_GeoMedia_Commands_ModalCommand_NotifyEndModal.htm)        | ::: summary                                                                                      |
| method](../icons/pubmethod.gif "Public method")     |                                                                                         | This method is invoked to notify that a Modal command is being started.                          |
|                                                     |                                                                                         | :::                                                                                              |
|                                                     |                                                                                         |                                                                                                  |
|                                                     |                                                                                         | (Inherited from [ModalCommand](T_Intergraph_GeoMedia_Commands_ModalCommand.htm).)                |
+-----------------------------------------------------+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------+
| ![Public                                            | [NotifyStartModal](M_Intergraph_GeoMedia_Commands_ModalCommand_NotifyStartModal.htm)    | ::: summary                                                                                      |
| method](../icons/pubmethod.gif "Public method")     |                                                                                         | This method is invoked to notify that a Modal command has finished processing.                   |
|                                                     |                                                                                         | :::                                                                                              |
|                                                     |                                                                                         |                                                                                                  |
|                                                     |                                                                                         | (Inherited from [ModalCommand](T_Intergraph_GeoMedia_Commands_ModalCommand.htm).)                |
+-----------------------------------------------------+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------+
| ![Protected                                         | [RemoveControl](M_Intergraph_GeoMedia_Commands_ModalCommand_RemoveControl.htm)          | ::: summary                                                                                      |
| method](../icons/protmethod.gif "Protected method") |                                                                                         | This method hides the dockable control specified during CreateControl method and removes it from |
|                                                     |                                                                                         | the dockable controls collection.                                                                |
|                                                     |                                                                                         | :::                                                                                              |
|                                                     |                                                                                         |                                                                                                  |
|                                                     |                                                                                         | (Inherited from [ModalCommand](T_Intergraph_GeoMedia_Commands_ModalCommand.htm).)                |
+-----------------------------------------------------+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------+
| ![Public                                            | [RemoveView](M_Intergraph_GeoMedia_Commands_ModelessCommand_RemoveView.htm)             | ::: summary                                                                                      |
| method](../icons/pubmethod.gif "Public method")     |                                                                                         | This method is invoked to notify the command that a map window is being removed from GeoMedia    |
|                                                     |                                                                                         | Application.                                                                                     |
|                                                     |                                                                                         | :::                                                                                              |
|                                                     |                                                                                         |                                                                                                  |
|                                                     |                                                                                         | (Overrides                                                                                       |
|                                                     |                                                                                         | [ModalCommand[]{#LSTAEAE31B5_11}](M_Intergraph_GeoMedia_Commands_ModalCommand_RemoveView.htm)    |
|                                                     |                                                                                         |                                                                                                  |
|                                                     |                                                                                         | RemoveView(MapWindow).)                                                                          |
+-----------------------------------------------------+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------+
| ![Public                                            | [RestoreEvents](M_Intergraph_GeoMedia_Commands_ModelessCommand_RestoreEvents.htm)       | ::: summary                                                                                      |
| method](../icons/pubmethod.gif "Public method")     |                                                                                         | The IgnoreEvents is invoked to notify the command to resume processing events for the specified  |
|                                                     |                                                                                         | map window.                                                                                      |
|                                                     |                                                                                         | :::                                                                                              |
|                                                     |                                                                                         |                                                                                                  |
|                                                     |                                                                                         | (Overrides                                                                                       |
|                                                     |                                                                                         | [ModalCommand[]{#LSTAEAE31B5_12}](M_Intergraph_GeoMedia_Commands_ModalCommand_RestoreEvents.htm) |
|                                                     |                                                                                         |                                                                                                  |
|                                                     |                                                                                         | RestoreEvents(MapWindow).)                                                                       |
+-----------------------------------------------------+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------+
| ![Public                                            | [SetStatus](M_Intergraph_GeoMedia_Commands_ModalCommand_SetStatus.htm)                  | ::: summary                                                                                      |
| method](../icons/pubmethod.gif "Public method")     |                                                                                         | The SetStatus method displays a message in one of the GeoMedia Application window panels.        |
|                                                     |                                                                                         | :::                                                                                              |
|                                                     |                                                                                         |                                                                                                  |
|                                                     |                                                                                         | (Inherited from [ModalCommand](T_Intergraph_GeoMedia_Commands_ModalCommand.htm).)                |
+-----------------------------------------------------+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------+
| ![Public                                            | [SetStatusMessage](M_Intergraph_GeoMedia_Commands_ModelessCommand_SetStatusMessage.htm) | ::: summary                                                                                      |
| method](../icons/pubmethod.gif "Public method")     |                                                                                         | Displays a message in the GeoMedia status bar                                                    |
|                                                     |                                                                                         | :::                                                                                              |
+-----------------------------------------------------+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------+
| ![Public                                            | [Terminate](M_Intergraph_GeoMedia_Commands_ModelessCommand_Terminate.htm)               | ::: summary                                                                                      |
| method](../icons/pubmethod.gif "Public method")     |                                                                                         | Terminate method is invoked when the command is being shut down.                                 |
|                                                     |                                                                                         | :::                                                                                              |
|                                                     |                                                                                         |                                                                                                  |
|                                                     |                                                                                         | (Overrides                                                                                       |
|                                                     |                                                                                         | [ModalCommand[]{#LSTAEAE31B5_13}](M_Intergraph_GeoMedia_Commands_ModalCommand_Terminate.htm)     |
|                                                     |                                                                                         |                                                                                                  |
|                                                     |                                                                                         | Terminate[]{#LSTAEAE31B5_14}                                                                     |
|                                                     |                                                                                         |                                                                                                  |
|                                                     |                                                                                         | .)                                                                                               |
+-----------------------------------------------------+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------+
| ![Public                                            | [ToString]{.nolink}                                                                     | ::: summary                                                                                      |
| method](../icons/pubmethod.gif "Public method")     |                                                                                         | Returns a string that represents the current object.                                             |
|                                                     |                                                                                         | :::                                                                                              |
|                                                     |                                                                                         |                                                                                                  |
|                                                     |                                                                                         | (Inherited from [Object]{.nolink}.)                                                              |
+-----------------------------------------------------+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------+
| ![Public                                            | [UpdateProgress](M_Intergraph_GeoMedia_Commands_ModalCommand_UpdateProgress.htm)        | ::: summary                                                                                      |
| method](../icons/pubmethod.gif "Public method")     |                                                                                         | The UpdateProgress method updates the progress bar. The progress value assigned by this method   |
|                                                     |                                                                                         | is compared to the progress bar range. The progress bar then fills in the number of blocks that  |
|                                                     |                                                                                         | represent the progress-value-to-total-range ratio.                                               |
|                                                     |                                                                                         | :::                                                                                              |
|                                                     |                                                                                         |                                                                                                  |
|                                                     |                                                                                         | (Inherited from [ModalCommand](T_Intergraph_GeoMedia_Commands_ModalCommand.htm).)                |
+-----------------------------------------------------+-----------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------+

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
GeoMedia Modeless commands may inherit from this class in order to
acquire commonly employed behavior.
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
[Intergraph.GeoMedia.Commands
Namespace](N_Intergraph_GeoMedia_Commands.htm)
:::
::::
::::::::::::::::::::::::::::::
:::::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2019 Intergraph Corporation. All Rights Reserved.
:::
