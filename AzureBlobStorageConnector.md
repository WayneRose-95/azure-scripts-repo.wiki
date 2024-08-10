# AzureBlobStorageConnector 

A class containing methods to interact with Azure Blob Storage within an Azure Storage Account using the [`azure-blob-storage`](https://pypi.org/project/azure-storage-blob/) package. 


# Methods 

# __ init __ 

Upon initialization of the class, the name of the Azure Storage Account, the `account_name`, and the Account Key can be provided. 



## Parameters 

`account_name` : `str` 

The name of the Azure Storage Account 

`account_key` : `str` 

The name of the account key linked to the Azure Storage Account 

For reference, the `Account Key` can be found in the Azure Portal under `Security + Networking > Access Keys`

Detailed Information can be found here: 

https://www.manageengine.com/ad-recovery-manager/finding-account-name-and-key-in-azure.html

## Example Usage 

```
# No storage account name or account_key provided 
azst = AzureBlobStorageConnector() 

# With storage account name or account_key provided (these are placeholders) 

azst = AzureBlobStorageConnector('mystorageaccount', 'YINMWQ*23897...') 

``` 

# create_connection_string 

Creates a connection string from the given `account_name` and `account_key` parameters provided 
from initalizing the main class. 

## Example Usage 

```
# With storage account name or account_key provided (these are placeholders) 

azst = AzureBlobStorageConnector('mystorageaccount', 'YINMWQ*23897...') 

conn_string = azst.create_connection_string() 

``` 

# create_blob_service_client 

Returns a `BlobServiceClient` object from a connection_string 

## Parameters 

`connection_string` : `str` 

A connection_string representing a connection to the Azure Storage Account. 

This can be found on the Azure Portal under `Security + Networking > Access Keys`

Or created through calling the `create_connection_string` method.   

## Returns 

`blob_service_client` : `BlobServiceClient` 

A `BlobServiceClient` object. 

## Example Usage 


### Using `create_connection_string` method 
```
# Using create_connection_string method 
azst = AzureBlobStorageConnector('mystorageaccount', 'YINMWQ*23897...') 

conn_string = azst.create_connection_string()

client = azst.create_blob_service_client(conn_string) 

```

### Without Using `create_connection_string` method 

```
# Without using create_connection_string method 
azst = AzureBlobStorageConnector('mystorageaccount', 'YINMWQ*23897...') 

conn_string = '<your connection string>'

client = azst.create_blob_service_client(conn_string) 
```

# retrieve_blob_client

Returns a `BlobClient` object which is used to retrieve objects inside a storage account. 

## Parameters 

`blob_service_client` : `BlobServiceClient` 

A `BlobServiceClient` object. 

`container_name` : `str` 

The name of the container inside the storage account. 

`blob_name` : `str` 

The name of the blob inside the storage_account

## Returns 

`blob_client` : `BlobClient` 

A blob_client object used to read in data from the container and blob names. 


## Example Usage 

```
# Using create_connection_string method 
azst = AzureBlobStorageConnector('mystorageaccount', 'YINMWQ*23897...') 

conn_string = azst.create_connection_string()

client = azst.create_blob_service_client(conn_string) 

blob_client = azst.get_blob_client('my-container', 'my_file.txt')

```

# retrieve_data_from_blob 

Retrieves a file from Azure Blob Storage

## Parameters 

`blob_client` : `BlobClient` 

A `BlobClient` object 

`file_name` : `str` 

The name of the file to be downloaded to the local machine. 

## Example Usage 

```
# Using create_connection_string method 
azst = AzureBlobStorageConnector('mystorageaccount', 'YINMWQ*23897...') 

conn_string = azst.create_connection_string()

client = azst.create_blob_service_client(conn_string) 

blob_client = azst.get_blob_client('my-container', 'my_file.txt')

azst.retrieve_data_from_blob(blob_client, 'my_file.txt') 

```

Upon successful execution, the file name should be downloaded to the desired file location. 

