The `Dml` class is designed to streamline and enhance DML operations within Salesforce.

It encapsulates standard DML keywords and Database methods, providing a simplified interface for CRUD operations. This class enables developers to easily mock DML operations, improving unit testing and reducing complexity.

## Constructing `Dml` Objects

`Dml` objects cannot be directly constructed via the `new` keyword. Instead, access the class and its methods via the `DatabaseLayer.Dml` static property:

```java
DatabaseLayer.Dml.doInsert(record);
```

The `DatabaseLayer` class is responsible for instantiating database objects of the correct type at runtime. In `@IsTest` context, developers can call `DatabaseLayer.useMocks()`, and an instance of the `MockDml` class will be returned instead:

```java
DatabaseLayer.useMocks();
Assert.isInstanceOfType(DatabaseLayer.Dml, MockDml.class, 'Not a mock');
```

## Performing DML

The `Dml` class contains methods which mirror the functionality of DML methods in the standard [`Database` class](https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apexref/apex_methods_system_database.htm), including its numerous method overloads.

Since DML keywords (like `insert`, `update`, and `delete`) are reserved, the `Dml` class's methods are prefixed with the "do" predicate. For example, `doInsert`, `doUpdate`, and `doDelete`.

```java
DatabaseLayer.Dml.doUpdate(account, false, System.AccessLevel.USER_MODE);
```

## Methods

### `doConvert`

Converts a lead into an account and contact, as well as (optionally) an opportunity, via [`Database.convertLead`](https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apexref/apex_methods_system_database.htm#apex_System_Database_convertLead).

### `doDelete`

Deletes an existing sObject record, such as an individual account or contact, from your organization's data, via [`Database.delete`](https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apexref/apex_methods_system_database.htm#apex_System_Database_delete) 

### `doDeleteAsync`

:warning: TODO!

### `doDeleteImmediate`

:warning: TODO!

### `doInsert`

:warning: TODO!

### `doInsertAsync`

:warning: TODO!

### `doInsertImmediate`

:warning: TODO!

### `doPublish`

:warning: TODO!

### `doUndelete`

:warning: TODO!

### `doUpdate`

:warning: TODO!

### `doUpdateAsync`

:warning: TODO!

### `doUpdateImmediate`

:warning: TODO!

### `doUpsert`

:warning: TODO!

### `emptyRecycleBin`

:warning: TODO!

### `releaseSavepoint`

:warning: TODO!

### `rollback`

:warning: TODO!

### `setSavepoint`

:warning: TODO!