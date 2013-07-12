As a software developer I need to provide a mechanism to set up the environment configuration so that values of the environment variables can be configured seamlessly for different environments like "Dev", "test", "production", etc.

There are different services provided by the node sdk such as:

* service management
* storage
 * blob
 * table
 * queue
* servicebus
* website management
* sql azure

The user can use the global configuration and helper methods to configure settings for a particular environment say: "production"

```javascript
azure.configure("production", function(c) {
    c.storage({ account: 'teststorage', key: '123456476546874687=='});
});
```

Now, the user needs to access the dev environment for which the storage account and the access key are different.

Note: The below is a much lower priority scenario

The values of configuration parameters can be changed without restarting the application

```javascript
azure.configure("dev", function(c) {
    c.storage({account: 'teststorage1', key: 'AAAAA123456476546874687=='});
});
```

These changes will be observed when creating new objects that use that configuration parameter; existing objects will continue to use the ones they were created with.

It also provides the concept of child configurations and lookup. Let us assume the following hierarchy of configurations.

                                                  [Root]
                                                     |
                                                     |
                                     ---------------------------------
                                     |               |                |
                                     |               |                |
                                   [Dev]           [Test]         [Production]
                                                     |
                                                     |
                                               ---------------
                                               |              |
                                               |              |
                                           [East US]      [West US]


NODE_ENV variable is set to Production.
```javascript process.env.NODE_ENV = 'Production';
azure.configure("Production", function (c)) {
    c.servicebus("settingone", "valueone");
    c.storage("ACCESS_KEY", "some value");
});
azure.configure("Test", function (c)) {
    c.servicebus("settingtwo", "valueone");
    c.storage("ACCESS_KEY", "some value");
    //creating a child configuration
    c.configure("East US", function(c2)) {
        c2.createBlobService("Access_key" "blah1");
    });
});
```

Inside the application if a particular setting is required for a specific environment, then it will look for the setting in the configuration. If it is not found then it will look in its parent and so forth until it reaches the Root. If it is not found in the Root then it searches for the default global value for that specific setting to set the value.


Talk about acceptance criteria.