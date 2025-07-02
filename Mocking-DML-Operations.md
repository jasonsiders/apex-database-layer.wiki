⚠️ TODO!

1. Ensure all DML statements in the code path to be tested use `DatabaseLayer.Dml` methods. Standard DML operations **_cannot_** be mocked.
2. Call [`DatabaseLayer.useMocks()`](./The-DatabaseLayer-Class#useMocks) or [`DatabaseLayer.useMockDml()`](./The-DatabaseLayer-Class#useMockDml). Now, any [Dml](./The-Dml-Class) operations will be processed by the [MockDml](./The-MockDml-Class) instead. 
3. Optionally inject errors, using the [`MockDml.shouldFail()`](./The-MockDml-Class#shouldFail) or [`MockDml.shouldFailIf()`](./The-MockDml-Class#shouldFailIf) methods. 

By default, `MockDml` operations will simulate a successful DML operation. Successful DML operations result in the following:
- If the record is inserted (or upserted, without an Id), it will be assigned a unique record Id which corresponds with its `SObjectType`. 
- The resulting database result object(s) (ex., `Database.SaveResult`) will have its `isSuccess` value set to _true_.
- Since the record(s) aren't _actually_ being processed by DML, you won't be able to retrieve the changes from the Salesforce database, via SOQL. Instead, leverage `MockDml`'s own [mock database](./The-MockDml.Database-Class). This mock database stores all records that were operated on, for each DML operation. You can access these through the `MockDml`'s properties, ex. `MockDml.INSERTED`.
