## Building SOQL Queries

Use `Soql` class's various builder methods to construct a SOQL query. Each of these methods returns a `Soql.Builder` instance, which can be used to support fluent query constrution:

```java
Soql accountQuery = DatabaseLayer.Soql.newQuery(Account.SObjectType)
  ?.addSelect(Account.Name)
  ?.addWhere(Account.Type, Soql.NOT_EQUALS, 'Internal')
  ?.withSecurityEnforced()
  ?.orderBy(Account.CreatedDate, Soql.SortDirection.DESCENDING)
  ?.setRowLimit(200)
  ?.toSoql();
List<Account> accounts = accountQuery?.query();
```

---

## Public Methods

### Building Queries

The `Soql` class includes several methods used to build SOQL queries. These methods are inherited from the [`Soql.Builder`](./The-Soql.Builder-Class) class, and are documented in that class's page. 

> _**Note:** The [`Soql.InnerQuery`](./The-Soql.InnerQuery-Class) and [`Soql.Subquery`](./The-Soql.Subquery-Class) also extend `Soql.Builder`, and share the same query-building methods.

Each of the query-building methods returns a `Soql.Builder` instance. This supports fluent query constrution, if desired:

```java
Soql accountQuery = DatabaseLayer.Soql.newQuery(Account.SObjectType)
  ?.addSelect(Account.Name)
  ?.addWhere(Account.Type, Soql.NOT_EQUALS, 'Internal')
  ?.withSecurityEnforced()
  ?.orderBy(Account.CreatedDate, Soql.SortDirection.DESCENDING)
  ?.setRowLimit(200)
  ?.toSoql();
List<Account> accounts = accountQuery?.query();
```

### Performing Queries

The `Soql` class contains several methods which provide parity with the query methods found in the standard [`Database`](https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apexref/apex_methods_system_database.htm) class:

#### `aggregateQuery`

Performs aggregate queries and returns results as a list of `Soql.AggregateResult` objects. This type wraps the `Schema.AggregateResult` objects to provide mockable results in tests.

- `List<Soql.AggregateResult> aggregateQuery()`

#### `countQuery`

Executes a count query, which should only contain aggregation functions like `COUNT()`. Returns the count of records that match the query.

- `Integer countQuery()`

#### `getQueryLocator`

Retrieves a `Soql.QueryLocator` object that can be used to iterate over query results.

- `Soql.QueryLocator getQueryLocator()`

#### `query`

Executes the query and returns the results as a list of `SObject`. Alternatively, this method can return results as a specific `returnType`, ie., for aggregate queries.

- `List<SObject> query()`
- `Object query(Type returnType)`

#### `queryFirst`

Fetches the first result of the query or returns `null` if no results are found. This method is useful for cases where only a single result is expected.

- `SObject queryFirst()`