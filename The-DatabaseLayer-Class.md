The `DatabaseLayer` class serves as a centralized access point for all DML and SOQL operations within the application. It simplifies and standardizes how database interactions are performed and tested.

It abstracts direct access to the Salesforce database by exposing the static properties `DatabaseLayer.Dml` and `DatabaseLayer.Soql`. Callers can use these properties to perform operations without tightly coupling their logic to platform-specific implementations.

Acting as a pseudo-namespace, the class organizes all database-related logic under a single, consistent API, promoting separation of concerns and reducing duplication across the codebase.

Developers can easily switch between real and mock implementations of database logic with a single line of code: `DatabaseLayer.useMocks()`. The framework internally tracks whether real or mock logic should be used and automatically provisions the appropriate instance, allowing for a seamless testing experience.

```java
// Perform real database operations!
List<Account> accounts = (List<Account>) DatabaseLayer.Soql.newQuery(Account.SObjectType)
  ?.addSelect(Account.OwnerId)
  ?.orderBy(Account.CreatedDate, Soql.SortDirection.DESCENDING)
  ?.setRowLimit(1)
  ?.toSoql()
  ?.query();
Account firstAccount = accounts?.get(0);
firstAccount.OwnerId = UserInfo.getUserId();
DatabaseLayer.Dml.doUpdate(firstAccount);
```

```java
// Perform mock database operations
DatabaseLayer.useMocks();
Account mockAccount = (Account) new MockRecord(Account.SObjectType)?.withId()?.toSObject();
// Query Mocking:
MockSoql.setGlobalMock().withResults(new List<Account>{ mockAccount });
List<Account> accounts = (List<Account>) DatabaseLayer.Soql.newQuery(Account.SObjectType)
  ?.addSelect(Account.OwnerId)
  ?.orderBy(Account.CreatedDate, Soql.SortDirection.DESCENDING)
  ?.setRowLimit(1)
  ?.toSoql()
  ?.query();
Assert.areEqual(0, Limits.getQueries(), 'Used real SOQL');
Assert.areEqual(1, accounts?.size(), 'Wrong # of Accounts returned');
// DML Mocking:
Account firstAccount = accounts?.get(0);
firstAccount.OwnerId = UserInfo.getUserId();
DatabaseLayer.Dml.doUpdate(firstAccount);
Assert.isTrue(MockDml.UPDATED.wasProcessed(firstAccount), 'Was not updated');
Assert.areEqual(0, Limits.getDmlStatements(), 'Used real DML');
```

---

## Properties

⚠️ TODO!

---

## Methods

⚠️ TODO!