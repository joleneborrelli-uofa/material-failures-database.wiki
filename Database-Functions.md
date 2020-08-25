All database functions are handled with Promises. On error, the promise rejects with an error message. On success, the promise resolves with the query result.

The `get`, `all` and `update` functions close the database connection after the query is executed.

***

#### openDatabase

##### Parameters
* mode: 
    * sqlite3.OPEN_READONLY  : open the database for read-only.
    * sqlite3.OPEN_READWRITE : open the database for reading and writing.

##### Function
Opens a connection to the database.

##### Returns
The database in one of the above modes.

***

#### get

##### Parameters
* sql       : the SQL query
* tablename : the name of the table being queried

##### Function
Executes an all query, where the first row that satisfies the query is returned.

##### Returns
````
{
    (field name) : <String|Integer>,
    ....
}
````
***

#### all

##### Parameters
* sql       : the SQL query
* tablename : the name of the table being queried

##### Function
Executes an all query, where all rows that satisfy the query are returned.

##### Returns
````
[
    {
        (field name) : <String|Integer>,
        ....
    },
    ....
]
````

***

#### update

##### Parameters
* sql       : the SQL query
* tablename : the name of the table being queried

##### Function
Updates a field in a table, according to the sql query.

##### Returns
Nothing
