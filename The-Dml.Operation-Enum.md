Enumerates all of the supported DML operations. The framework uses this in the [`Dml.Request`](./The-Dml.Request-Class) class to determine what type operation is being processed. Values include:

- `DO_CONVERT`
- `DO_DELETE`
- `DO_INSERT`
- `DO_PUBLISH`
- `DO_PURGE`
- `DO_UNDELETE`
- `DO_UPDATE`
- `DO_UPSERT`

> :warning: Note: This enum was introduced in v2.4.0. It will eventually replace the `MockDml.Operation` enum, which will be removed in v3.0.0.