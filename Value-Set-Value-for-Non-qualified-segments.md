Value Set Values for non-qualified segments should be based on a single value set.

EBS allows you to reuse the same value sets for different segments.

Incorta (or any BI) cannot reuse the same table for joining to different columns from the same table.

One alias for each segment is required.

The question is whether we should reuse the data across the different segments.

Note:  I run into exactly the same issue in designing Flexfield support for OBIA / OTBI Enterprise.
