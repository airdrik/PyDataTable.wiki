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

Parsers include csv, fixed-width text (provided column information in a particular format), XML (in the format created by the datatable_util.XML generator), and pysql cursor.

## datatable_util
Contains a few other useful bits and pieces, including output formatters (csv, xml, fixed-width) and column filters

## hierarchies
Contains methods and classes for dealing with data in a hierarchical fashion.  

## myxml
A home-brewed xml parser with aims to be pythonic, faithful, flexible and simple.

myxml aims to maintain complete fidelity to the original document, including all whitespace which other xml parsers tend to discard.  It also provides a number of useful features for simple navigation through the elements of the document, including xpath-like searching (why use XPath when you can use functional filtering).

The main differences from amara(.bindery) (other than representation) include:

* attributes are accessed via bracket-access rather than dot-access (there is no conflict if an attribute and a child node have the same name).

* find method (as well as other methods provided in XmlNodeList like withChildNode, withAttribute, etc) replaces the need to do xpath searching.
