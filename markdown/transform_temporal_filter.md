###### Temporal Filter Transformation {#t342953 .heading6}

Temporal filters are applied on the data of any feature class that
supports start- and end-date columns, such as the GeoMedia Desktop
transaction management data formats. You can select a filter to select
only changed records, to select a snapshot, or to select a snapshot with
retired records.

**Temporal Filter**

**Create date column**

Displays a drop-down list of the date attribute names for a given
feature class if attributes with the date type exist. You can select
which attribute to use as the start date.

**Retire date column**

Displays a drop-down list of the date attribute names for a given
feature class if attributes with the date type exist. You can select
which attribute to use as the end date.

**Start time** and **Browse**

The start date and time that you specify. You can also enter this
information using the **Browse** button.

**End time** and **Browse**

The end date and time that you specify. You can also enter this
information using the **Browse** button.

**Filter type**

**Snapshot (without retired records)**

When selected, returns the dataset without retired records for that time
span.

**Snapshot (with retired records)**

When selected, returns the dataset with retired records for that time
span.

**Changes (temporal data only)**

When selected, returns only the subset of the data that has changes for
that time span.
