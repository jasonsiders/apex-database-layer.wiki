Using `DatabaseLayer.Soql`, you can easily engage mocks to test your code without directly interacting with the Salesforce database. You can read more about this technique, and why it's so valuable [here](./Why-Mock-Database-Operations).

## Setting Up Mocks
First, ensure all SOQL statements in the code path to be tested use `DatabaseLayer.Soql` class. Standard SOQL operations, via inline SOQL queries or `Database.query` methods cannot be mocked.

Next, call `DatabaseLayer.useMocks()` or `DatabaseLayer.useMockSoql()` as the first line of your apex test. Now, any `Soql` operations will be processed by `MockSoql` instead.

Next, define logic that tells your mocked queries what to return when they run. See [**Simulating SOQL Queries**](./Mocking-Soql-Queries#Simulating-SOQL-Queries) for more details.

Finally, call the code you want to test. As it runs, the framework will run the `MockSoql` logic you defined, instead of retrieving query results from the Salesforce database:

```java
DatabaseLayer.useMocks();
// Use the `MockRecord` class to generate a mock account to be returned by the query:
Account account = (Account) new MockRecord(Account.SObjectType)?.withId()?.toSObject();
// All queries globally should return this account:
MockSoql.setGlobalMock().withResults(new List<Account>{ account });
// Run the query - this will use MockSoql:
List<Account> results = (List<Account>) DatabaseLayer.Soql.newQuery(Account.SObjectType)
  ?.setRowLimit(1)
  ?.toSoql()
  ?.query();
Assert.areEqual(1, results?.size(), 'Wrong # of results');
Assert.areEqual(account?.Id, results?.get(0)?.Id, 'Did not return mock account');
```

## Simulating SOQL Queries
By default, all `MockSoql` objects will return an empty list of results, but you can configure your queries to behave in one of the following ways:

- Return a static list of results each time your query runs
- Throw a static `Exception` each time your query runs.
- Dynamically determine the results of the query, using custom logic in the [`MockDml.ConditionalLogic`](./The-MockDml.ConditionalLogic-Interface) interface.

Each of these behaviors can be defined for all queries encountered during a transaction, using the static [`MockDml.setGlobalMock()`](./The-MockDml-Class#setGlobalMock) method. Or, they can be defined for each individual query, using the instance [`setMock()`](./The-MockDml-Class#setMock) method.

### Simulating Successful Queries

### Simulating Failed Queries
⚠️ TODO!

## Special Cases
⚠️ TODO!

### Mocking Aggregate Queries
⚠️ TODO!

### Mocking Query Locators
⚠️ TODO!