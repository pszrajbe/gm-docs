# Accelerators Object

### Description

The **Accelerators** object is a collection of **Accelerator** objects.
This collection contains methods and properties that manage and return
information about items in the collection. Methods for the
**Accelerators** collection object provide the following controls for
the collection:

- Add or remove individual Accelerator objects to the collection.
- Update the accelerator table and store the customized table in the
  registry.
- Reset the accelerator table to its default state and delete any
  customized accelerators stored in the registry.
- Return a specific Accelerator object from the collection.

Properties for the **Accelerators** collection object provide the
following controls and information:

- Return a pointer to the **Application** object.
- Return a pointer to the collection\'s parent object.
- Return a count of all **Accelerator** objects in the collection.

### Remarks

Create and define **Accelerator** objects outside of the application
before adding them to the collection. To do this, dimension these
objects as \"New Accelerator\" types or use the **CreateObject** method.
Use the **Accelerator** properties to define the accelerator and the
**Accelerators**.**Add** method to include the new **Accelerator**
object in the collection.

An accelerator table contains the accelerator bindings. This table is in
the registry. Stored bindings reflect the **Accelerators** collection at
the time it was last updated. Therefore, the **Update** method must be
used to register changes to **Accelerator** objects in the collection.

Original, pre-defined accelerator bindings are always available for
recall. Resetting the **Accelerators** collection reloads the
accelerator table with the application\'s preset bindings. As a result,
**Accelerator** objects created and modified through automation are
lost.
