Indicates the direction of the _ORDER BY_ clause. 

Use this in conjunction with the `orderBy` SOQL method. For example:

```java
Soql soql = DatabaseLayer.Soql
  ?.newQuery(Opportunity.SObjectType)
  ?.orderBy(Opportunity.Amount, Soql.SortDirection.DESCENDING)
  ?.toSoql();
```

---

## Values
