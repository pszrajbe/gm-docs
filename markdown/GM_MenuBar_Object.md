# MenuBar Object

### Description

The **MenuBar** object represents all menu items available through the
menu system when a given environment (Map View, Data View, or No
Document) is active. In addition to owning the collection of menu items,
the **MenuBar** object manages the menu memory storage and retrieval.

Methods for the **MenuBar** object provide the following controls:

- Update the stored menu for the active environment in the registry. The
  stored menu is updated to reflect the current configuration of the
  **MenuItems** collection owned by the **MenuBar** object.
- Reset the menu for the active environment to the state described in
  the application\'s resource file.

Properties for the **MenuBar** object provide the following information
and controls:

- Return the **MenuItems** collection owned by the **MenuBar** object.
- Return the name of the **MenuBar** object.
- Return a pointer to the **Application** object and to the parent
  object.

### Remarks
