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

