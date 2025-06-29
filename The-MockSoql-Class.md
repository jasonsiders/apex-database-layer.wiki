This class extends the `Soql` class, and simulates queries made by `Soql` objects in `@IsTest` context when the framework is configured to use mocks. 

The framework returns a `MockSoql` instance whenever [DatabaseLayer.Soql.newQuery](./The-DatabaseLayer.SoqlProvider-Class#newQuery) is called after `DatabaseLayer.useMocks()` or `DatabaseLayer.useMockSoql()` is called. 

Unlike `Soql`, `MockSoql` objects do not query the Salesforce database. Their queries return records based on custom logic injected by developers as part of the test.

Here is an example apex test that uses `MockSoql`:

```java
@IsTest
static void someTest() {
  DatabaseLayer.useMocks();
  // Since useMocks was called, this should be a MockSoql object:
  Soql accountQuery = DatabaseLayer.Soql.newQuery(Account.SObjectType);
  // Inject some results that will be returned when the query runs:
  Account acc = new MockRecord(Account.SObjectType)
    ?.withId()
    ?.toSObject();
  MockSoql.setGlobalMock().withResults(new List<Account>{ acc });

  Test.startTest();
  List<Account> results = (List<Account>) accountQuery?.query();
  Test.stopTest();
  
  Assert.areEqual(1, results?.size(), 'Wrong # of Accounts returned');
  Assert.areEqual(acc?.Id, results?.get(0)?.Id, 'Did not return mock account');
}
```