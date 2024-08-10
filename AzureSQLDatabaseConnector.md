# AzureSQLDatabaseConnector 
A class which allows connections to an Azure SQL database. 

Currently, only Microsoft SQL Server database engines are supported. 

Extra supported engines (in development):  

- PostgreSQL
- MySQL
- MariaDB 
- Oracle 

# Methods 

## __ init __ 
Upon initialization of the class, the following attributes are initialized. 

- `server` : The name of the database server 
- `database` : The database name 
- `username` : The username to the database
- `password` : The password of the username
- `driver` : The driver to be used to connect to the database (default: `'{ODBC Driver 18 for SQL Server}'`

These attributes are set to `None` by default apart from the `driver` attribute. 

## create_connection_string 

Creates a connection string from the `driver`, `server`, `database` , `username` and `password` attributes 

### Returns 

`connection_string` : str` 

A connection string formed from the above attributes. 


### Example Usage 

```
# Note that the attributes are placeholders 

azdb = AzureSQLDatabaseConnector()

azdb.create_connection_string() 

```


## initalise_database_engine

Initalises a `sqlalchemy` `Engine` object from a `connection_string` 

### Parameters 

`connection_string` : `str` 

A connection_string representing a connection to the database. 

### Returns 

`engine` : `Engine` 

A sqlalchemy engine object. 

### Example Usage 

```
azdb = AzureSQLDatabaseConnector()

conn_string = azdb.create_connection_string() 

az_engine = azdb.initialise_database_engine(conn_string) 

```

## test_connection

Tests the connection to the Azure SQL database using the `sqlalchemy` `Engine` object. 

Upon successful connection the message `Connection Successful` will be shown in the console. 

An `OperationalError` is raised upon failure. 

### Parameters 

`engine` : `Engine` 

A `sqlalchemy` `Engine` object. 

### Example Usage 

```
azdb = AzureSQLDatabaseConnector()

conn_string = azdb.create_connection_string() 

az_engine = azdb.initialise_database_engine(conn_string)

az_engine.test_connection(az_engine) 
 


```


