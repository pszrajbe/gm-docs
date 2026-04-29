# Legend Object

### Description

The **Legend** object now exclusively manages the display of data and
offers no user interface. The user interface is provided by the
**GMLegendView** Control object.

The **Legend** object fires events that permit the legend user
interface, as well as other components and/or custom components, to
track changes such as the addition and removal of legend entries. The
events provide information about the **LegendEntry** object and the
collection in which the object resides. When the collection is not
explicitly given, it can be derived from the parent object of the
**LegendEntry**, which is a **Legend** or **LegendEntry** object. The
**Legend** and **LegendEntry** object both have a **LegendEntries**
collection, which is the collection object in which the original
**LegendEntry** is contained.

The legend is not dependent on the desktop **MapView**; it instead
performs its rendering through the chosen **DrawingObject**. However, it
does still optionally interact with its parent object (the **MapView**
and **Legends** objects) in order to provide the following
functionality:

- The **Parent** property is used to get to the selected and highlighted
  object lists that exist from the **MapView**.
- The **Parent** property is used to send an *InvalidRectangle* to the
  **MapView**.
- The **Parent** property is used to guarantee that the name being
  entered for a legend is unique within the **Legends** collection.
