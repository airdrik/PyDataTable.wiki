## Creating a DataTable
DataTables can be constructed using an iterator where either the first element is the list of headers and all other elements are lists whose items correspond to the headers in the first element, or all elements are dicts (with common keys, though the constructor will fill in any missing keys).  A DataTable can also be constructed from another DataTable (copy-constructor - rows and columns are copied, individual cells are shared), or from a string - given a parse method which takes the string and returns an iterator as above.

Sample code for parsing a CSV file:
```python
>>> from datatable import DataTable
>>> import csv
>>> with open('Data Table file') as f:
...     reader = csv.DictReader(f)
...     table = DataTable(reader)
```

datatable_parsers provides several parsers for different sources of data such as csv, fixed-width, Xml, Html and DB-API 2 cursors:
```python
>>> # parse csv data
>>> from datatable_parsers import parseCsv, fromHtmlTable, fromCursor
>>> with open('myData.csv') as f:
...     table = parseCsv(f)
... 
>>> # parse tables out of html
>>> rq = requests.get('http://url/with/html/table/data')
>>> table = fromHtmlTable(rq.text)
>>>
>>> # create DataTable from sql cursor
>>> cursor = conn.exec('select * from table')
>>> table = fromCursor(cursor)
>>>
```

## Viewing the data
The default representation of a DataTable object displays the number of rows in the table and the column headers:
```python
>>> table = DataTable([['hello', 'world'], ['hi', "ya'll"], ['good', 'day']])
>>> table
Rows:2
Headers:
['hello', 'world']
```
To print the content, just print (prints using fixed-width format - columns aligned using spaces):
```python
>>> print(table)
hello world
hi    ya'll
good  day
```
## basic usage patterns
the DataTable class defines many ways of manipulating the data in the table.  
You can iterate over the content of the table
```python
>>> for row in table:
...     print(row)
{'world': "ya'll", 'hello': 'hi'}
{'world': 'day', 'hello': 'good'}
```
you can filter the content (either by the content of a single column, or by the content of an entire row)
```python
>>> print(table.filter(lambda row: row['hello'] == 'hi'))
hello world
hi    ya'll
>>> print(table.column('hello').filter('hi'))
hello world
hi    ya'll
>>> print(table.hello.filter('hi'))
hello world
hi    ya'll
```
you can add columns
```python
>>> print(table.extend({'today': 'March 11, 2011'})) # operator: &
hello today          world
hi    March 11, 2011 ya'll
good  March 11, 2011 day

>>> # headers are automatically sorted
>>> # keys are new headers, values are what gets added to each row
>>> # values may be methods which take a row and return the new column value
>>> print(table & {'oddGreeting': lambda row: row['world'] == "ya'll"})
oddGreeting hello world
True        hi    ya'll
False       good  day
```
remove columns
```python
>>> print(table.exclude('world')) # operator: ^
hello
hi
good
    
>>> print(table.project('world') # operator: /
world
ya'll
day

>>> # can use a single string or list of strings to select columns by name
>>> # or a method which takes a DataColumn and returns if it should be included/excluded
>>> print(table / (lambda c: 'day' in c))
world
ya'll
day
```
add rows
```python
>>> print(table.append({'hello':'ola', 'world':'amigo})) # operator: +
hello world
hi    ya'll
good  day
ola   amigo
    
>>> #can a add single dict, a list of dicts or another DataTable - so long as the headers match
```
or remove rows
```python
>>> print(table.remove({'hello':'hi', 'world':"ya'll"})) # operator: -
hello world
good  day
```
You can also access rows using standard list indexing
```python
>>> table[0]
{'hello':'hi', 'world':"ya'll"}
>>> print(table[:1]) #slices return DataTable objects
hello world
hi    ya'll
```
### DataColumn
When you use "table.<column_name>", you get a DataColumn object.  This is mainly for convenience, and is a proxy to the values in the table rows corresponding to that column.  
It supports iterating
```python
>>> for greet in table.hello:
...     print(greet)
hi
good
```
Indexed access
```python
>>> print(table.hello[0])
hi
```
and filtering (including filter by single value, by list of values or by filter function)
```python
>>> print(table.hello.filter('hi'))
hello world
hi    ya'll
>>>print(table.world.filter(lambda w: "'" not in w))
hello world
good  day
```

_in datatable_alt, the DataColumn actually contains the data - rows are generated on-the-fly by taking the values for each DataColumn with the same index.  Otherwise the api's should be the same_