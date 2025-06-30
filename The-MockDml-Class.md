This class extends the `Dml` class, and simulates operations performed `Dml` objects in `@IsTest` context when the framework is configured to use mocks. 

The framework automatically uses to a `MockDml` instance for DML operations whenever `DatabaseLayer.Dml` is called after `DatabaseLayer.useMocks()` or `DatabaseLayer.useMockDml()` is called. 

Unlike `Dml`, `Dml` objects do not interact with the Salesforce database. Their operations "simulates" a successful DML operation by default, though it's possible to configure DML failures. 

Since DML operations do not interact with the Salesforce database, changes processed via `MockDml` cannot be retrieved from the Database using traditional SOQL queries. Instead, callers can refer to a "mock database" via static `MockDml` properties to access records that were inserted, updated, etc.

Here is an example apex test that uses `MockDml`:

```java
@IsTest 
static void someTest() {
  DatabaseLayer.useMocks();
  Account account = new Account();

  Test.startTest();
  DatabaseLayer.Dml.doInsert(account);
  Test.stopTest();

  // The Account wasn't actually inserted, but it appears to be!
  Assert.isNotNull(account?.Id, 'Missing Account Id');
  Assert.isTrue(MockDml.INSERTED.wasProcessed(account?.Id, 'Account was not inserted');
}
```

---

## Properties

### `CONVERTED`

⚠️ TODO!

### `DELETED`

⚠️ TODO!

### `FAILURES`

⚠️ TODO!

### `INSERTED`

⚠️ TODO!

### `PUBLISHED`

⚠️ TODO!

### `PURGED`

⚠️ TODO!

### `SAVEPOINTS`

⚠️ TODO!

### `UNDELETED`

⚠️ TODO!

### `UPDATED`

⚠️ TODO!

### `UPSERTED`

⚠️ TODO!

## Methods

> 💡 **Tip:** `MockDml` inherits all of the same methods as its parent `Dml` class, documented [here](./The-Dml-Class#Methods).

### `eraseAllHistories`

⚠️ TODO!

### `shouldFail`

⚠️ TODO!

### `shouldFailIf`

⚠️ TODO!

### `shouldSucceed`

⚠️ TODO!

⚠️ TODO!