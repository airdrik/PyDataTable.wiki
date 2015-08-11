One might ask why I created PyDataTable instead of just using NumPy or PyTables.  The first part of the answer is that I wasn't aware of these at the time that I started putting PyDataTable together.  The second part of the answer is that taking a look at these other solutions, they didn't offer the style of access that I wanted.  

## NumPy
PyDataTable is very different from NumPy.  

* NumPy primarily focusses on homogeneous 1-or-more dimentional arrays, whereas PyDataTable is strictly 2-dimensional arrays but contain heterogeneous data.  

* In NumPy named "column" access (really indexing using string keys) is a secondary feature that you have to use extra syntax to set up, whereas in PyDataTable named column access is the primary way of accessing data (so much so that I've set up column access via getattribute on the DataTable, as well as introduced an "AttributeDict" extension of the dict object which allows both d['key'] and d.key for keys that are valid python identifiers).  

* NumPy generally treats individual elements as distinct items, though they can be arranged in rows and iterated/filtered/etc. using standard python iteration and comprehension syntax, it still doesn't treat a "row" as a contiguous unit.  In PyDataTable, a row of data is the basic sub-unit of a table: iteration is over the rows of the table, filtering is done by rows of data.  While there are operations which may change the content of a given row, it is generally maintained as a contiguous unit.

* NumPy focuses on and is optimized for mathematical/scientific operations on primarily numerical data.  PyDataTable focuses more on filtering and aggregating of data for data analysis.

## PyTables
PyTables is very similar in structure and could be used as a possible back-end, but the style of access is different from what I want.  

* Both PyTables and PyDataTable are used to represent a table in a database (in the case of PyTables, the database is the HDF5 data set), represent data as a collection of rows which are collections of key-value pairs.

* PyTables' representation of a table is mainly a proxy to the underlying table data which allows the table size to grow beyond the bounds of the computer's memory, changes made to the tables are reflected in the file on disk.  PyDataTable is (currently) in-memory only, which increases the amount of flexibility of the in-memory object, while changes made in the table in memory are not reflected in the table on disk.  

* PyDataTable is intended more for (interactive) manipulating the content of the table in memory, and focuses on ease of analysing the data for patterns.

## Pandas
Pandas, in particular pandas' DataFrame actually fits the space that PyDataTable was intended to fill very well.  I haven't explored pandas much, mostly because PyDataTable fills my needs and is familiar/comfortable for me.  As a result, I can't say if there is anything which PyDataTable offers above what you get with Pandas, or vice-versa.  