To ensure a table exists, call createTableIfNotExists:

```javascript
var tableService = azure.createTableService();
tableService.createTableIfNotExists('tasktable', function(error){
    if(!error){
        // Table exists
    }
});
```

A new entity can be added by calling **insertEntity**:

```javascript
var tableService = azure.createTableService(),
task1 = {
    PartitionKey : 'tasksSeattle',
    RowKey: '1',
    Description: 'Take out the trash',
    DueDate: new Date(2011, 12, 14, 12) 
};
tableService.insertEntity('tasktable', task1, function(error){ 
    if(!error){
        // Entity inserted
    }
});
```

The method **queryEntity** can then be used to fetch the entity that was just inserted:

```javascript
var tableService = azure.createTableService();
tableService.queryEntity('tasktable', 'tasksSeattle', '1', function(error, serverEntity){
    if(!error){
        // Entity available in serverEntity variable
    }
});
```

# Methods

## getServiceProperties([options], callback)

Gets the properties of a storage account’s Table service, including Windows Azure Storage Analytics.

<dl>
  <dt>[options]</dt>
  <dd>(object) The request options</dd>
  <dt>[options.timeoutIntervalInMs]</dt>
  <dd>(int) The timeout interval, in milliseconds, to use for the request.</dd>
  <dt>callback</dt>
  <dd>(function(error, servicePropertiesResult, response)) The callback function</dd>
</dl>

## setServiceProperties(serviceProperties, [options], callback)

Sets the properties of a storage account’s Table service, including Windows Azure Storage Analytics.

You can also use this operation to set the default request version for all incoming requests that do not have a version specified.

<dl>
  <dt>serviceProperties</dt>
  <dd>(object) The service properties</dd>
  <dt>[options]</dt>
  <dd>(object) The request options</dd>
  <dt>[options.timeoutIntervalInMs]</dt>
  <dd>(int) The timeout interval, in milliseconds, to use for the request.</dd>
  <dt>callback</dt>
  <dd>(function(error, response)) The callback function</dd>
</dl>

## getTable(table, [options], callback)

Gets a table properties.

<dl>
  <dt>table</dt>
  <dd>(string) The table name</dd>
  <dt>[options]</dt>
  <dd>(object) The request options</dd>
  <dt>[options.timeoutIntervalInMs]</dt>
  <dd>(int) The timeout interval, in milliseconds, to use for the request.</dd>
  <dt>callback</dt>
  <dd>(function(error, tableResult, response)) The callback function</dd>
</dl>

## createTable(table, [options], callback)

Creates a new table within a storage account.

Create a table with the given table name.  This will return an error if the table already exists.

<dl>
  <dt>table</dt>
  <dd>(string) The table name</dd>
  <dt>[options]</dt>
  <dd>(object) The request options</dd>
  <dt>[options.timeoutIntervalInMs]</dt>
  <dd>(int) The timeout interval, in milliseconds, to use for the request.</dd>
  <dt>callback</dt>
  <dd>(function(error, tableResult, response)) The callback function</dd>
</dl>

## createTableIfNotExists(table, [options], callback)

Creates a new table within a storage account if it doesn't exist.

<dl>
  <dt>table</dt>
  <dd>(string) The table name</dd>
  <dt>[options]</dt>
  <dd>(object) The request options</dd>
  <dt>[options.timeoutIntervalInMs]</dt>
  <dd>(int) The timeout interval, in milliseconds, to use for the request.</dd>
  <dt>callback</dt>
  <dd>(function(error, created, response)) The callback function</dd>
</dl>

## deleteTable(table, [options], callback)

Deletes a table from a storage account.

<dl>
  <dt>table</dt>
  <dd>(string) The table name</dd>
  <dt>[options]</dt>
  <dd>(object) The request options</dd>
  <dt>[options.timeoutIntervalInMs]</dt>
  <dd>(int) The timeout interval, in milliseconds, to use for the request.</dd>
  <dt>callback</dt>
  <dd>(function(error, successful, response)) The callback function</dd>
</dl>

## queryTables([options], callback)

Enumerates the tables in a storage account.

<dl>
  <dt>[options]</dt>
  <dd>(object) The request options</dd>
  <dt>[options.nextTableName]</dt>
  <dd>(string) The next table name marker.</dd>
  <dt>[options.timeoutIntervalInMs]</dt>
  <dd>(int) The timeout interval, in milliseconds, to use for the request.</dd>
  <dt>callback</dt>
  <dd>(function(error, queryTablesResult, response)) The callback function</dd>
</dl>

## queryEntity(table, partitionKey, rowKey, [options], callback)

Queries an entity in a table.

<dl>
  <dt>table</dt>
  <dd>(string) The table name</dd>
  <dt>partitionKey</dt>
  <dd>(string) The partition key</dd>
  <dt>rowKey</dt>
  <dd>(string) The row key</dd>
  <dt>[options]</dt>
  <dd>(object) The request options</dd>
  <dt>[options.timeoutIntervalInMs]</dt>
  <dd>(int) The timeout interval, in milliseconds, to use for the request.</dd>
  <dt>callback</dt>
  <dd>(function(error, tableEntity, response)) The callback function</dd>
</dl>

## queryEntities(tableQuery, [options], callback)

<dl>
  <dt>tableQuery</dt>
  <dd>(TableQuery) The query to perform</dd>
  <dt>[options]</dt>
  <dd>(object) The request options</dd>
  <dt>[options.timeoutIntervalInMs]</dt>
  <dd>(int) The timeout interval, in milliseconds, to use for the request.</dd>
  <dt>callback</dt>
  <dd>(function(error, queryEntitiesResult, queryEntitiesContinuation, response)) The callback function</dd>
</dl>