Indicates the direction of the SOQL `ORDER BY` clause. Use this in conjunction with the [orderBy](./The-Soql.Builder-Class#orderBy) builder method. 

```java
Soql soql = DatabaseLayer.Soql
  ?.newQuery(Opportunity.SObjectType)
  ?.orderBy(Opportunity.Amount, Soql.SortDirection.DESCENDING)
  ?.toSoql();
```

---

## Values

- `ASCENDING`
- `DESCENDING`