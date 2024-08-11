# AzureSQLDatabaseConnector 
A class which allows connections to an Azure SQL database. 

Supports the following database engines 

- SQL Server 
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


## load_credentials 

Load either `.json` or `.yaml` file into a python `dict` object. 
Allows users to read credentials for databases without exposing said credentials directly inside code. 

### Parameters 

- `file_name` : `str` 

The name of the file. 

- `file_type` : `str` = `json` or `yaml` 

The type of file to be read. 

Either `.yaml` or `.json` files can be parsed using this method. 

### Returns 
- `credentials_file` : `dict` 

A Python dict object containing the credentials to the database. 


### Example Usage 

```

azdb = AzureSQLDatabaseConnector()

# Loading in a .json file 
azdb.load_credentials('my_creds.json', 'json')

# Loading in a .yaml file 
azdb.load_credentials('my_creds.yaml', 'yaml')

```

## create_connection_string 

Creates a connection string from the `driver`, `server`, `database` , `username` and `password` attributes 

### Parameters 

- `credentials_file` : `dict` 

A dictionary containing credentials to the database

The credentials file must contain the following keys: 

- database_type
- dbapi 
- server_name
- username
- password 
- database
- port

Or a `KeyError` will be raised. 

### Returns 

`connection_string` : str` 

A connection string formed from the above attributes. 


### Example Usage 

```

azdb = AzureSQLDatabaseConnector()

creds_file = azdb.load_credentials('my_creds.json', 'json') 

azdb.create_connection_string(creds_file) 

```


## initalise_database_engine

Initalises a `sqlalchemy` `Engine` object from a `connection_string` 

### Parameters 

- `connection_string` : `str` 

A connection_string representing a connection to the database. 

= `database_engine` : `str` 

A string representing the `database_engine` to be used. Default `None` 

If the string `mssql` is passed in as an argument to the `database_engine` parameter, then the connection string will be created to connect to SQL Server. 

### Returns 

- `engine` : `Engine` 

A sqlalchemy engine object. 

### Example Usage 

```
azdb = AzureSQLDatabaseConnector()

creds_file = azdb.load_credentials('my_creds.json', 'json') 

azdb.create_connection_string(creds_file) 

conn_string = azdb.create_connection_string(creds_file) 

# for connecting to mssql database engine 
az_engine = azdb.initialise_database_engine(conn_string, 'mssql')

# others such as postgresql, oracle, mysql etc. 
az_engine = azdb.initialise_database_engine(conn_string)
 
```

## test_connection

Tests the connection to the Azure SQL database using the `sqlalchemy` `Engine` object. 

Upon successful connection the message `Connection Successful` will be shown in the console. 

An `OperationalError` is raised upon failure. 

### Parameters 

- `engine` : `Engine` 

A `sqlalchemy` `Engine` object. 

### Example Usage 

```
azdb = AzureSQLDatabaseConnector()

conn_string = azdb.create_connection_string() 

az_engine = azdb.initialise_database_engine(conn_string)

az_engine.test_connection(az_engine) 
 
```


