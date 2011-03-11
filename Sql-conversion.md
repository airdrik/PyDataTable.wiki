This page is to describe how to do some of the operations that you would do in SQL using PyDataTable.  Most of the operations in SQL can be done using the different methods and operators available on the DataTable class

In these examples, I'll assume that there are the database and PyDataTable tables Employees and Earnings, where Employees has the columns: FirstName, LastName, UserName, ID; and Earnings has the columns: EmployeeID, Date, Amount

### SELECT
The SELECT statement in SQL is used to pick which columns you want to include in your result set.  
This can be replecated by using the add column and remove column operators.  
For the SQL statement: 
    SELECT FirstName, LastName FROM Employees

The equivalent using PyDataTable would be:
    >>> print Employees / ('FirstName', 'LastName')
    
    >>> # or using the exclude - the difference is mainly preference
    >>> print Employees ^ ('UserName', 'ID')

In SQL you can also generate columns in the select statement:
    SELECT FirstName, LastName, ID <= 20 AS IsManager FROM Employees
In PyDataTable, you would use the add columns operator, then select the columns you want:
    >>> print Employees & {'IsManager' : lambda row: row.ID <= 20} / ('FirstName', 'LastName', 'IsManager')

In SQL adding the DISTINCT key word to the query will remove duplicate records:
    SELECT DISTINCT LastName FROM Employees
In PyDataTable, you can use the distinct() method - this requires you to have first selected your columns, so you need to wrap that sub-result either in another variable or in parentheses
    >>> LastNames = Employees / 'LastName'
    >>> print LastNames.distinct()

Note that in PyDataTable, selecting a single column still returns a DataTable, not a DataColumn like Employees.LastName would (though you can get the same result by using: "print '\n'.join(set(Employees.LastName)) - but only because we are selecting a single column)
### WHERE
The WHERE statement in SQL is used to filter the resulting rows from the result set.
This can be replecated using the filter method.
In SQL:
    SELECT FirstName, LastName FROM Employees
        WHERE ID <= 20
In PyDataTable:
    >>> print Employees.filter(lambda row: row.ID <= 20) / ('FirstName', 'LastName')

    >>> # or since the filter is on a single column:
    >>> print Employees.ID.filter(lambda id: id <= 20) / ('FirstName', 'LastName')

### JOIN
In SQL the JOIN statement is used to merge the results from two or more tables:
    SELECT FirstName, LastName, Date, Earnings FROM Employees
        JOIN Earnings ON Employees.ID = Earnings.EmployeeID
In PyDataTable, there is a join method which will perform a similar task.  First parameter is the next table to join, second parameter is the join parameters which is a dict of <field in first> to <field in second> 
    >>> print Employees.join(
    ...        Earnings, {'ID': 'EmployeeID'}
    ...    ) / ('FirstName', 'LastName', 'Date', 'Earnings')

_yes it is restricted to column names - computed join parameters need to be added as extra columns on one or the other table, or worked out in a subsequent call to filter_

By default PyDataTable does a Left outer join (that is, rows in the first which don't have matching rows in the second will have the new fields filled in with None).  Right and Left outer join behavior can be changed by setting the leftJoin and rightJoin parameters to True or False.

You can also add a prefix to the columns joined from the second table by setting the otherFieldPrefix parameter - useful for joining tables which have some of the same column names.  On column name conflicts, the column in the first table is selected.
### Aggregation
The SQL uses the GROUP BY statement to aggregate results, this also allows using aggregate methods to collect the results.
For instance, say we want to sum up how much money each employee has made, we can write something like this:
    SELECT FirstName, LastName, SUM(Amount) AS TotalEarnings FROM Employees
        JOIN Earnings ON Employees.ID = Earnings.EmployeeID
        GROUB BY FirstName, LastName
In PyDataTable, this is handled using the aggregate method, which takes the columns for the Group By, and a dict of NewColumnName -> AggregateMethod class
    >>> from datatable import AggregateMethods
    >>> print Employees.join(
    ...        Earnings, {'ID': 'EmployeeID'}
    ...    ).aggregate(
    ...        ('FirstName', 'LastName'), {'TotalEarnings': AggregateMethods.Sum('Amount')}
    ...    )

For the AggregateMethod class, you can use any of the classes in the AggregateMethods enum (generally take the original field in their constructor), or you can use your own callable which gets called on each bucket (another DataTable which contains the rows for a given group) and returns the result for that bucket.

The SQL HAVING clause is merely an extra call to filter after call to aggregate: 
In SQL:
    SELECT FirstName, LastName, SUM(Amount) AS TotalEarnings FROM Employees
        JOIN Earnings ON Employees.ID = Earnings.EmployeeID
        GROUB BY FirstName, LastName
        HAVING TotalEarnings > 100000
In PyDataTable:
    >>> print Employees.join(
    ...        Earnings, {'ID': 'EmployeeID'}
    ...    ).aggregate(
    ...        ('FirstName', 'LastName'), {'TotalEarnings': AggregateMethods.Sum('Amount')}
    ...    ).TotalEarnings.filter(lambda te: te > 100000)

_While you can just sit and chain these calls together to make big long statements, some of these calls can take some time to compute and there is no caching, so if you expect to reuse some of the intermediate results, cache them yourself in a local variable.
Also note that while the database engine will usually compute the most efficient execution path for a given query, based on the contents of the tables and any indices available, PyDataTable executes the calls according to standard python execution ordering, so it is up to you to generate an optimal execution path_
