This class decorates a `Schema.AggregateResult`, which cannot be mocked otherwise. Objects of this type are returned by the [`aggregateQuery`](./The-Soql-Class#aggregateQuery) SOQL method, and can be mocked by the `MockSoql.AggregateResult` class

#### `get`

Calls the underlying `Schema.AggregateResult` object's `get` method. The `key` parameter refers to the field alias if one is assigned, or the parameter's index in query preceded by the `expr` if one is not assigned (x, `expr0`).

- `get(String key)`

