###### Custom Transformation {#t342946 .heading6}

You can use a custom transformation to write a COM .dll with at least
one public class. The class should correspond to a given interface.
Then, when a feature set uses that transformation, a new field is
created on the feature set whose content is defined by the COM .dll. The
interface essentially gets, as input, items like the recordset and
current row, and should provide a value as output.

**Custom Property**

**Component prog ID**

The Prog ID of the custom COM .dll.

**Field name**

Lets you define the field name of the new field that is created by the
custom transformation on the feature set destination feature.

**Field type**

A drop-down list of valid field types from which you can select the type
of the new destination field.

**Field subtype**

A drop-down list of valid subtypes from which you can select the subtype
of the new destination field.

**Parameters**

Lets you define the parameters that are required by the custom
transformation.  A value for each parameter is defined.
