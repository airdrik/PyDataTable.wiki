This page describes the other modules included in the repository

## datatable_aggregate
Contains classes for use with the DataTable.aggregate method (akin to SQL GROUP BY clause)

## datatable_diff
Module to use for diffing two DataTables.  

Given a list of keys which (should) uniquely identify a row (the same row in the two different DataTables), produces a result set reporting any differences, including the fields which changed for a given row, rows which couldn't be matched, and "buckets" where more than one row had the same values for the given keys - if there were the same number of rows in the two different tables for a given bucket, it matches the rows up according to their order in the original tables.

result sets can be inspected by iterating over them, filtering by some criteria, printing, etc.  

Expected differences can be excluded by using the checkRemove method

## datatable_parsers
Module containing various ways to get a DataTable from different formats.

Parsers include csv, fixed-width text (provided column information in a particular format), XML (in the format created by the datatable_util.XML generator), HTML table, and DB-API 2 cursor.

## datatable_util
Contains a few other useful bits and pieces, including AttributeDict, output formatters (csv, xml, fixed-width) and column filters

## datatable_stream
Adds streaming capabilities to DataTable, inspired by Java 8 and reactive stream processing, where you build up a pipeline of operations to be performed on the data, but no processing is done until a terminal operation is performed (get the nth item, collect the results in a list, get the total, get the weighted average, etc.)

## hierarchies
An alternative hierarchical representation of data, essentially an indexed DataTable.  You can acquire a Hierarchy using DataTable.index.  From there you can still iterate over the rows, but the primary access method is focused on traversing the hierarchy in the order of the keys specified.

## hierarchy_aggregate
Aggregation methods for use by Hierarchy.aggregate.