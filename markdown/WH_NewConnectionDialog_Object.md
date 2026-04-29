# NewConnectionDialog Object

### Description

The **New Connection** dialog box can be used for listing the GDO data
servers installed for a GeoMedia product and for connecting to a
warehouse.

The existing **Warehouse Connection wizard** component is retained so
that existing users of the wizard will not be affected. The **New
Connection** dialog box is available through the public API in the
GeoMedia object model.

The **New Connection** dialog box provides the following functionality:

1.  Lists all the GDO data servers available to the product.\
2.  Enables the user to choose one of the data servers.\
3.  Displays the connection properties control corresponding to the
    selected GDO data server and captures the connection parameters.\
4.  Optionally enables the user to use the AFM Proxy server to serve as
    a proxy for eligible data servers.\
5.  Connects to the warehouse using the captured connection parameters,
    creating a Connection object and appending it to the **Connections**
    collection.
