# GFeatureClass Interface

### Description

The **GFeatureClass** interface generates feature objects that are
grouped as members of the same logical feature class. Every feature
models one real world object. Objects that implement this interface know
the source of data for one feature class, and are responsible for
maintaining a set of data selections from this data source.

The feature class object is capable of returning different
**GRecordset** objects opened for the data that is described by this
feature class. The feature class addresses data from one table in the
data warehouse.

In addition, a feature class supports a set of events. The object firing
events is not responsible for creating transactions around the event
logic. It is the responsibility of the components interacting with the
object that fires events to put it in a transaction.

### Remarks
