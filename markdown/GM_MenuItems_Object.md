# MenuItems Object

### Description

The **MenuItems** object is a collection of **MenuItem** objects owned
by the active **MenuBar** object. This collection is used for
customizing the menu for the active environment. To customize the menu,
use the **MenuItems** collection object to add and delete menu items.
When the desired configuration exists, use the **MenuBar**.**Update**
method to write the configuration to memory and to the registry.

Methods for the **MenuItems** collection provide the following controls:

- Add **MenuItem** objects to the collection.
- Remove **MenuItem** objects from the collection.
- Return a specified **MenuItem** object.

Properties for the **MenuItems** collection provide the following
information and controls:

- Return a pointer to the **Application** object.
- Return a pointer to the collection\'s parent object.
- Return a count of all **MenuItem** objects in the collection.

### Remarks

To add an entry to the menu:

1.  Create and define **MenuItem** objects outside of the application
    before adding them to the collection. To do this, dimension these
    objects as \"New MenuItem\" types or use the **CreateObject**
    method.
2.  Use the **MenuItem** properties to define the menu entry.
3.  Use the **MenuItems**.**Add** method to include the new **MenuItem**
    object in the collection.
4.  Use the **MenuBar**.**Update** method to rewrite the menu to include
    the new entry.

------------------------------------------------------------------------

**Note:** The **MenuBar**.**ResetAll** method overwrites the current
contents of the **MenuItems** collection.

------------------------------------------------------------------------
