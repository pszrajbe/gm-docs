###### Minimum Requirements for Executing Schema Remodeler {#t342931 .heading6}

In order to execute Schema Remodeler, you need to have as a minimum the
following files or options defined:

**If your output type is output to database**:

- A transformation warehouse (.*dwt* file), which you can either create,
  open if it already exists, or import (from an existing transformation
  warehouse)
- At least one source connection
- The target connection, with appropriate Commit interval
- At least one feature set, with at least one attribute mapping

**If your output type is export to file**:

-  A transformation warehouse (.*dwt* file), which you can create or
  open if it already exists
- At least one source connection
- The export format, folder of the file to be exported, and a coordinate
  system file
- At least one feature set with the appropriate export parameters set,
  and with at least one attribute mapping
