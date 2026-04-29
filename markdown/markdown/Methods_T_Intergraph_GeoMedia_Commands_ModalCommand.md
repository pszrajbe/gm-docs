::: {#PageHeader .pageHeader}
Intergraph GeoMedia Command Base Classes
:::

:::::::::: pageBody
::::::::: {#TopicContent .topicContent}
+-----------------------------------------------------------------------+
| # ModalCommand Methods                                                |
+-----------------------------------------------------------------------+

[]{.introStyle}

The [ModalCommand](T_Intergraph_GeoMedia_Commands_ModalCommand.htm) type
exposes the following members.

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID0RBToggle
.collapseToggle}Methods]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID0RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID0RB', event)"
tabindex="0"}
:::

::: {#ID0RBSection .collapsibleSection}
+-----------------------------------------------------+--------------------------------------------------------------------------------------+-------------------------------------+
|                                                     | Name                                                                                 | Description                         |
+=====================================================+======================================================================================+=====================================+
| ![Public                                            | [Activate](M_Intergraph_GeoMedia_Commands_ModalCommand_Activate.htm)                 | ::: summary                         |
| method](../icons/pubmethod.gif "Public method")     |                                                                                      | This method is invoked when the     |
|                                                     |                                                                                      | command is being activated.         |
|                                                     |                                                                                      | :::                                 |
+-----------------------------------------------------+--------------------------------------------------------------------------------------+-------------------------------------+
| ![Public                                            | [AddView](M_Intergraph_GeoMedia_Commands_ModalCommand_AddView.htm)                   | ::: summary                         |
| method](../icons/pubmethod.gif "Public method")     |                                                                                      | This method is invoked to notify    |
|                                                     |                                                                                      | the command that a map window has   |
|                                                     |                                                                                      | been added to GeoMedia Application. |
|                                                     |                                                                                      | :::                                 |
+-----------------------------------------------------+--------------------------------------------------------------------------------------+-------------------------------------+
| ![Public                                            | [BeginProgress](M_Intergraph_GeoMedia_Commands_ModalCommand_BeginProgress.htm)       | ::: summary                         |
| method](../icons/pubmethod.gif "Public method")     |                                                                                      | The BeginProgress method enables    |
|                                                     |                                                                                      | the progress bar display in         |
|                                                     |                                                                                      | GeoMedia Application window\'s      |
|                                                     |                                                                                      | progress bar panel.                 |
|                                                     |                                                                                      | :::                                 |
+-----------------------------------------------------+--------------------------------------------------------------------------------------+-------------------------------------+
| ![Public                                            | [BeginWaitCursor](M_Intergraph_GeoMedia_Commands_ModalCommand_BeginWaitCursor.htm)   | ::: summary                         |
| method](../icons/pubmethod.gif "Public method")     |                                                                                      | The BeginWaitCursor method changes  |
|                                                     |                                                                                      | the cursor to the wait cursor when  |
|                                                     |                                                                                      | the GeoMedia Application window is  |
|                                                     |                                                                                      | active.                             |
|                                                     |                                                                                      | :::                                 |
+-----------------------------------------------------+--------------------------------------------------------------------------------------+-------------------------------------+
| ![Public                                            | [CanActivate](M_Intergraph_GeoMedia_Commands_ModalCommand_CanActivate.htm)           | ::: summary                         |
| method](../icons/pubmethod.gif "Public method")     |                                                                                      | This method is invoked to check if  |
|                                                     |                                                                                      | the command can be activated given  |
|                                                     |                                                                                      | it\'s current state.                |
|                                                     |                                                                                      | :::                                 |
+-----------------------------------------------------+--------------------------------------------------------------------------------------+-------------------------------------+
| ![Public                                            | [CanDeactivate](M_Intergraph_GeoMedia_Commands_ModalCommand_CanDeactivate.htm)       | ::: summary                         |
| method](../icons/pubmethod.gif "Public method")     |                                                                                      | This method is invoked to check if  |
|                                                     |                                                                                      | the command can be deactivated      |
|                                                     |                                                                                      | given it\'s current state.          |
|                                                     |                                                                                      | :::                                 |
+-----------------------------------------------------+--------------------------------------------------------------------------------------+-------------------------------------+
| ![Public                                            | [CanEnable](M_Intergraph_GeoMedia_Commands_ModalCommand_CanEnable.htm)               | ::: summary                         |
| method](../icons/pubmethod.gif "Public method")     |                                                                                      | This method is invoked to check if  |
|                                                     |                                                                                      | the command can be enabled.         |
|                                                     |                                                                                      | :::                                 |
+-----------------------------------------------------+--------------------------------------------------------------------------------------+-------------------------------------+
| ![Protected                                         | [CreateControl](M_Intergraph_GeoMedia_Commands_ModalCommand_CreateControl.htm)       | ::: summary                         |
| method](../icons/protmethod.gif "Protected method") |                                                                                      | The CreateControl method creates a  |
|                                                     |                                                                                      | dockable control by the specified   |
|                                                     |                                                                                      | ProgID, Caption and DockLocation    |
|                                                     |                                                                                      | with the DockRestrictionsm and      |
|                                                     |                                                                                      | appends it to dockable controls     |
|                                                     |                                                                                      | collection of the GeoMedia          |
|                                                     |                                                                                      | Application.                        |
|                                                     |                                                                                      | :::                                 |
+-----------------------------------------------------+--------------------------------------------------------------------------------------+-------------------------------------+
| ![Public                                            | [Deactivate](M_Intergraph_GeoMedia_Commands_ModalCommand_Deactivate.htm)             | ::: summary                         |
| method](../icons/pubmethod.gif "Public method")     |                                                                                      | This method is invoked when the     |
|                                                     |                                                                                      | command is being deactivated.       |
|                                                     |                                                                                      | :::                                 |
+-----------------------------------------------------+--------------------------------------------------------------------------------------+-------------------------------------+
| ![Public                                            | [Dispose[]{#LST3037C47A_0}](M_Intergraph_GeoMedia_Commands_ModalCommand_Dispose.htm) | ::: summary                         |
| method](../icons/pubmethod.gif "Public method")     |                                                                                      | The Dispose method for the Modal    |
|                                                     |                                                                                      | command                             |
|                                                     |                                                                                      | :::                                 |
+-----------------------------------------------------+--------------------------------------------------------------------------------------+-------------------------------------+
| ![Protected                                         | [Dispose(Boolean)](M_Intergraph_GeoMedia_Commands_ModalCommand_Dispose_1.htm)        | ::: summary                         |
| method](../icons/protmethod.gif "Protected method") |                                                                                      | Performs freeing, releasing, or     |
|                                                     |                                                                                      | resetting unmanaged resources.      |
|                                                     |                                                                                      | Standard virtual overload for       |
|                                                     |                                                                                      | IDisposable pattern.                |
|                                                     |                                                                                      | :::                                 |
+-----------------------------------------------------+--------------------------------------------------------------------------------------+-------------------------------------+
| ![Public                                            | [EndProgress](M_Intergraph_GeoMedia_Commands_ModalCommand_EndProgress.htm)           | ::: summary                         |
| method](../icons/pubmethod.gif "Public method")     |                                                                                      | The EndProgress method disables the |
|                                                     |                                                                                      | progress bar display in GeoMedia    |
|                                                     |                                                                                      | Application window\'s progress bar  |
|                                                     |                                                                                      | panel.                              |
|                                                     |                                                                                      | :::                                 |
+-----------------------------------------------------+--------------------------------------------------------------------------------------+-------------------------------------+
| ![Public                                            | [EndWaitCursor](M_Intergraph_GeoMedia_Commands_ModalCommand_EndWaitCursor.htm)       | ::: summary                         |
| method](../icons/pubmethod.gif "Public method")     |                                                                                      | The EndWaitCursor method changes    |
|                                                     |                                                                                      | the cursor from the wait cursor to  |
|                                                     |                                                                                      | the previous cursor.                |
|                                                     |                                                                                      | :::                                 |
+-----------------------------------------------------+--------------------------------------------------------------------------------------+-------------------------------------+
| ![Public                                            | [Equals]{.nolink}                                                                    | ::: summary                         |
| method](../icons/pubmethod.gif "Public method")     |                                                                                      | Determines whether the specified    |
|                                                     |                                                                                      | object is equal to the current      |
|                                                     |                                                                                      | object.                             |
|                                                     |                                                                                      | :::                                 |
|                                                     |                                                                                      |                                     |
|                                                     |                                                                                      | (Inherited from [Object]{.nolink}.) |
+-----------------------------------------------------+--------------------------------------------------------------------------------------+-------------------------------------+
| ![Protected                                         | [Finalize](M_Intergraph_GeoMedia_Commands_ModalCommand_Finalize.htm)                 | ::: summary                         |
| method](../icons/protmethod.gif "Protected method") |                                                                                      | Finalizer for the Modal command     |
|                                                     |                                                                                      | :::                                 |
|                                                     |                                                                                      |                                     |
|                                                     |                                                                                      | (Overrides                          |
|                                                     |                                                                                      | [Object[]{#LST3037C47A_1}]{.nolink} |
|                                                     |                                                                                      |                                     |
|                                                     |                                                                                      | Finalize[]{#LST3037C47A_2}          |
|                                                     |                                                                                      |                                     |
|                                                     |                                                                                      | .)                                  |
+-----------------------------------------------------+--------------------------------------------------------------------------------------+-------------------------------------+
| ![Public                                            | [GetHashCode]{.nolink}                                                               | ::: summary                         |
| method](../icons/pubmethod.gif "Public method")     |                                                                                      | Serves as the default hash          |
|                                                     |                                                                                      | function.                           |
|                                                     |                                                                                      | :::                                 |
|                                                     |                                                                                      |                                     |
|                                                     |                                                                                      | (Inherited from [Object]{.nolink}.) |
+-----------------------------------------------------+--------------------------------------------------------------------------------------+-------------------------------------+
| ![Public                                            | [GetType]{.nolink}                                                                   | ::: summary                         |
| method](../icons/pubmethod.gif "Public method")     |                                                                                      | Gets the [Type]{.nolink} of the     |
|                                                     |                                                                                      | current instance.                   |
|                                                     |                                                                                      | :::                                 |
|                                                     |                                                                                      |                                     |
|                                                     |                                                                                      | (Inherited from [Object]{.nolink}.) |
+-----------------------------------------------------+--------------------------------------------------------------------------------------+-------------------------------------+
| ![Public                                            | [Help](M_Intergraph_GeoMedia_Commands_ModalCommand_Help.htm)                         | ::: summary                         |
| method](../icons/pubmethod.gif "Public method")     |                                                                                      | This method is invoked to provide   |
|                                                     |                                                                                      | context specific help for the       |
|                                                     |                                                                                      | command.                            |
|                                                     |                                                                                      | :::                                 |
+-----------------------------------------------------+--------------------------------------------------------------------------------------+-------------------------------------+
| ![Protected                                         | [HideControl](M_Intergraph_GeoMedia_Commands_ModalCommand_HideControl.htm)           | ::: summary                         |
| method](../icons/protmethod.gif "Protected method") |                                                                                      | This method hides the dockable      |
|                                                     |                                                                                      | control specified during            |
|                                                     |                                                                                      | CreateControl method.               |
|                                                     |                                                                                      | :::                                 |
+-----------------------------------------------------+--------------------------------------------------------------------------------------+-------------------------------------+
| ![Public                                            | [IgnoreEvents](M_Intergraph_GeoMedia_Commands_ModalCommand_IgnoreEvents.htm)         | ::: summary                         |
| method](../icons/pubmethod.gif "Public method")     |                                                                                      | The IgnoreEvents is invoked to      |
|                                                     |                                                                                      | notify the command to halt          |
|                                                     |                                                                                      | processing events for the specified |
|                                                     |                                                                                      | map window.                         |
|                                                     |                                                                                      | :::                                 |
+-----------------------------------------------------+--------------------------------------------------------------------------------------+-------------------------------------+
| ![Public                                            | [Initialize](M_Intergraph_GeoMedia_Commands_ModalCommand_Initialize.htm)             | ::: summary                         |
| method](../icons/pubmethod.gif "Public method")     |                                                                                      | Initialize method for the command   |
|                                                     |                                                                                      | class.                              |
|                                                     |                                                                                      | :::                                 |
+-----------------------------------------------------+--------------------------------------------------------------------------------------+-------------------------------------+
| ![Protected                                         | [MemberwiseClone]{.nolink}                                                           | ::: summary                         |
| method](../icons/protmethod.gif "Protected method") |                                                                                      | Creates a shallow copy of the       |
|                                                     |                                                                                      | current [Object]{.nolink}.          |
|                                                     |                                                                                      | :::                                 |
|                                                     |                                                                                      |                                     |
|                                                     |                                                                                      | (Inherited from [Object]{.nolink}.) |
+-----------------------------------------------------+--------------------------------------------------------------------------------------+-------------------------------------+
| ![Public                                            | [NotifyEndModal](M_Intergraph_GeoMedia_Commands_ModalCommand_NotifyEndModal.htm)     | ::: summary                         |
| method](../icons/pubmethod.gif "Public method")     |                                                                                      | This method is invoked to notify    |
|                                                     |                                                                                      | that a Modal command is being       |
|                                                     |                                                                                      | started.                            |
|                                                     |                                                                                      | :::                                 |
+-----------------------------------------------------+--------------------------------------------------------------------------------------+-------------------------------------+
| ![Public                                            | [NotifyStartModal](M_Intergraph_GeoMedia_Commands_ModalCommand_NotifyStartModal.htm) | ::: summary                         |
| method](../icons/pubmethod.gif "Public method")     |                                                                                      | This method is invoked to notify    |
|                                                     |                                                                                      | that a Modal command has finished   |
|                                                     |                                                                                      | processing.                         |
|                                                     |                                                                                      | :::                                 |
+-----------------------------------------------------+--------------------------------------------------------------------------------------+-------------------------------------+
| ![Protected                                         | [RemoveControl](M_Intergraph_GeoMedia_Commands_ModalCommand_RemoveControl.htm)       | ::: summary                         |
| method](../icons/protmethod.gif "Protected method") |                                                                                      | This method hides the dockable      |
|                                                     |                                                                                      | control specified during            |
|                                                     |                                                                                      | CreateControl method and removes it |
|                                                     |                                                                                      | from the dockable controls          |
|                                                     |                                                                                      | collection.                         |
|                                                     |                                                                                      | :::                                 |
+-----------------------------------------------------+--------------------------------------------------------------------------------------+-------------------------------------+
| ![Public                                            | [RemoveView](M_Intergraph_GeoMedia_Commands_ModalCommand_RemoveView.htm)             | ::: summary                         |
| method](../icons/pubmethod.gif "Public method")     |                                                                                      | This method is invoked to notify    |
|                                                     |                                                                                      | the command that a map window is    |
|                                                     |                                                                                      | being removed from GeoMedia         |
|                                                     |                                                                                      | Application.                        |
|                                                     |                                                                                      | :::                                 |
+-----------------------------------------------------+--------------------------------------------------------------------------------------+-------------------------------------+
| ![Public                                            | [RestoreEvents](M_Intergraph_GeoMedia_Commands_ModalCommand_RestoreEvents.htm)       | ::: summary                         |
| method](../icons/pubmethod.gif "Public method")     |                                                                                      | The IgnoreEvents is invoked to      |
|                                                     |                                                                                      | notify the command to resume        |
|                                                     |                                                                                      | processing events for the specified |
|                                                     |                                                                                      | map window.                         |
|                                                     |                                                                                      | :::                                 |
+-----------------------------------------------------+--------------------------------------------------------------------------------------+-------------------------------------+
| ![Public                                            | [SetStatus](M_Intergraph_GeoMedia_Commands_ModalCommand_SetStatus.htm)               | ::: summary                         |
| method](../icons/pubmethod.gif "Public method")     |                                                                                      | The SetStatus method displays a     |
|                                                     |                                                                                      | message in one of the GeoMedia      |
|                                                     |                                                                                      | Application window panels.          |
|                                                     |                                                                                      | :::                                 |
+-----------------------------------------------------+--------------------------------------------------------------------------------------+-------------------------------------+
| ![Public                                            | [Terminate](M_Intergraph_GeoMedia_Commands_ModalCommand_Terminate.htm)               | ::: summary                         |
| method](../icons/pubmethod.gif "Public method")     |                                                                                      | Terminate method is invoked when    |
|                                                     |                                                                                      | the command is being shut down.     |
|                                                     |                                                                                      | :::                                 |
+-----------------------------------------------------+--------------------------------------------------------------------------------------+-------------------------------------+
| ![Public                                            | [ToString]{.nolink}                                                                  | ::: summary                         |
| method](../icons/pubmethod.gif "Public method")     |                                                                                      | Returns a string that represents    |
|                                                     |                                                                                      | the current object.                 |
|                                                     |                                                                                      | :::                                 |
|                                                     |                                                                                      |                                     |
|                                                     |                                                                                      | (Inherited from [Object]{.nolink}.) |
+-----------------------------------------------------+--------------------------------------------------------------------------------------+-------------------------------------+
| ![Public                                            | [UpdateProgress](M_Intergraph_GeoMedia_Commands_ModalCommand_UpdateProgress.htm)     | ::: summary                         |
| method](../icons/pubmethod.gif "Public method")     |                                                                                      | The UpdateProgress method updates   |
|                                                     |                                                                                      | the progress bar. The progress      |
|                                                     |                                                                                      | value assigned by this method is    |
|                                                     |                                                                                      | compared to the progress bar range. |
|                                                     |                                                                                      | The progress bar then fills in the  |
|                                                     |                                                                                      | number of blocks that represent the |
|                                                     |                                                                                      | progress-value-to-total-range       |
|                                                     |                                                                                      | ratio.                              |
|                                                     |                                                                                      | :::                                 |
+-----------------------------------------------------+--------------------------------------------------------------------------------------+-------------------------------------+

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
[ModalCommand Class](T_Intergraph_GeoMedia_Commands_ModalCommand.htm)
:::

::: seeAlsoStyle
[Intergraph.GeoMedia.Commands
Namespace](N_Intergraph_GeoMedia_Commands.htm)
:::
:::::
:::::::::
::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2019 Intergraph Corporation. All Rights Reserved.
:::
