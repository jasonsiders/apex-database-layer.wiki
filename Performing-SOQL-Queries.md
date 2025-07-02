To retrieve records from the database using Apex Database Layer, developers can use the [Soql](./The-Soql-Class) class. 

## Building Queries
Create a new `Soql` object by calling [`DatabaseLayer.Soql.newQuery`](./The-DatabaseLayer.SoqlProvider-Class#newQuery).

`Soql` employs a builder pattern that allows you to flexibly generate a query that matches your specifications. You can view all of the available query-building methods [here](./The-Soql.Builder-Class). 

Once your query is ready to "build", use the [`toSoql()`](./The-Soql-Class#toSoql) method to cast the query back to a concrete `Soql` instance:

```java
Soql query = DatabaseLayer.Soql.newQuery(Account.SObjectType)
  ?.addSelect(Account.CreatedDate, Account.Name, Account.OwnerId)
  ?.addWhere(Account.OwnerId, Soql.EQUALS, UserInfo.getUserId())
  ?.orderBy(Account.CreatedDate, Soql.SortDirection.DESCENDING)
  ?.setRowLimit(1)
  ?.toSoql();
System.debug(query);
// "SELECT Id, CreatedDate, Name, OwnerId FROM Account WHERE OwnerId = '005000000000000000' ORDER BY CreatedDate DESC LIMIT 1"
```

As shown above, printing the query will output the actual query to be executed. 

## Executing Queries
⚠️ TODO!