## Creating a DataTable
DataTables can be constructed using an iterator where either the first element is the list of headers and all other elements are lists whose items correspond to the headers in the first element, or all elements are dicts (with common keys, though the constructor will fill in any missing keys).  A DataTable can also be constructed from another DataTable (copy-constructor - rows and columns are copied, individual cells are shared), or from a string - given a parse method which takes the string and returns an iterator as above.

Sample code for parsing a CSV file:

    >>> from datatable import DataTable
    >>> import csv
    >>> with open('Data Table file') as f:
    ...     reader = csv.DictReader(f)
    ...     table = DataTable(reader)

_I can provide a Python DB-API or QtSql adaptor module - I currently have implementations for both, though they are pretty straight-forward to set up_

## Viewing the data
The default representation of a DataTable object displays the number of rows in the table and the column headers:

    >>> table = DataTable([['hello', 'world'], ['hi', "ya'll"], ['good', 'day']])
    >>> table
    Rows:2
    Headers:
    ['hello', 'world']

To print the content, just print (prints using fixed-width format - columns alligned using spaces):

    >>> print table
    hello world
    hi    ya'll
    good  day

## basic usage patterns
the DataTable class defines many ways of manipulating the data in the table.  
You can iterate over the content of the table
    >>> for row in table:
    ...     print row
    {'world': "ya'll", 'hello': 'hi'}
    {'world': 'day', 'hello': 'good'}
you can filter the content (either by the content of a single column, or by the content of an entire row)
    >>> print table.filter(lambda row: row['hello'] == 'hi') # DataTable.filter takes a method which takes a dict and returns if the dict should be included
    hello world
    hi    ya'll
    
    >>> print table.column('hello').filter('hi') #same as above.  You can also access columns using table.<column_name>, e.g. table.hello. ...
    hello world
    hi    ya'll

you can add columns
    >>> print table & {'today': 'March 11, 2011'} #keys are new headers, values are what gets added to each row
    hello today          world
    hi    March 11, 2011 ya'll
    good  March 11, 2011 day

    >>> # headers are automatically sorted
    >>> # values may be methods which take a row and return the new column value
    >>> print table & {'badGreeting': lambda row: row['world'] == "ya'll"}
    badGreeting hello world
    True        hi    ya'll
    False       good  day

remove columns
    >>> print table ^ 'world' #use xor to exclude columns 
    hello
    hi
    good
    
    >>> print table / 'world' #use divide to select columns
    world
    ya'll
    day

    >>> # can use a single string or list of strings to select columns by name
    >>> # or a method which takes a DataColumn and returns if it should be included/excluded
    >>> print table / (lambda c: 'day' in c)
    world
    ya'll
    day
add rows
    >>> print table + {'hello':'ola', 'world':'amigo}
    hello world
    hi    ya'll
    good  day
    ola   amigo
    
    >>> #can a add single dict, a list of dicts or another DataTable - so long as the headers match
or remove rows
    >>> print table - {'hello':'hi', 'world':"ya'll"}
    hello world
    good  day

You can also access rows using standard list indexing
    >>> table[0]
    {'hello':'hi', 'world':"ya'll"}
    >>> print table[:1] #slices return DataTable objects
    hello world
    hi    ya'll

### DataColumn
When you use "table.<column_name>", you get a DataColumn object.  This is mainly for convenience, and is a proxy to the values in the table rows corresponding to that column.  
It supports iterating
    >>> for greet in table.hello:
    ...     print greet
    hi
    good

Indexed access
    >>> print table.hello[0]
    hi

filtering (see above - can filter on single value, list of values, or using a filter method which operates on the values for that column), and sorting (sorts table by content of this column)

_in datatable_alt, the DataColumn actually contains the data - rows are generated on-the-fly by taking the values for each DataColumn with the same index.  Otherwise the api's should be the same_