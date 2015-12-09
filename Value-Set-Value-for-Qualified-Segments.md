The values are a UNION of the values from the value sets used in the segments from each structure.

1. Find the Flexfield
1. Find the structure of the Flexfield
1. Find the qualified segments of each structure
1. Find the value set associated with these segments
1. Generate the SELECT statement for the value set if the value set is a Table based
1. Use the standard SQL statement for the Independent value sets.  Since the SELECT and FROM are the same, the Value SET ID or Value Set Code will be IN and the SQL can be shared across the segments from different structures
1. Use the standard SQL statement for the Dependent value sets

For dependent value set, we need to think of whether we use concatenation of the values from two value sets, or we can use two columns.





