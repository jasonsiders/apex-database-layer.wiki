Performing DML using `apex-database-layer` is simple!

The framework wraps the standard `Database` class, and has 1:1 parity with its DML [methods](https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apexref/apex_methods_system_database.htm). 

To leverage the framework, simply use the `DatabaseLayer.Dml` equivalent of any `Database` DML method. In most cases, this means adding the "do" predicate to the front of the method name, since `insert`, `update`, etc. are reserved keywords in apex:

```java
// Don't use these standard Database methods or DML keywords:
insert account;
Database.insert(account);
Database.insert(account, false);
Database.insert(account, false, System.AccessLevel.SYSTEM_MODE);
// Use the DatabaseLayer.Dml equivalent:
DatabaseLayer.Dml.doInsert(account);
DatabaseLayer.Dml.doInsert(account, false);
DatabaseLayer.Dml.doInsert(account, false, System.AccessLevel.SYSTEM_MODE);
```
