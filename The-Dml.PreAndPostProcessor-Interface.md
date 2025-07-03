This interface defines logic to be run just before, and/or just after DML operations are run. You can use this for logging, or other specialized use cases.

Read more about how this plugin works [**here**](./Plugin:-Dml.PreAndPostProcessor).

Example:

```apex
public class MyPlugin implements Dml.PreAndPostProcessor {
  // This sample PreAndPostProcessor logs DML operations, using Nebula Logger:
  public void processPreDml(Dml.Request request) {
    Logger.finest('About to process ' + this.getLogSuffix(request))?.setRecord(request?.records);
    Logger.finest(msg)?.setRecord(request?.records);
  }

  public void processPostDml(Dml.Request request, List<Object> results) {
    Logger.finest('Processed ' + this.getLogSuffix(request))?.setRecord(request?.records);
  }

  private String getLogSuffix(Dml.Request req) {
    return req?.numRecords + ' ' + req?.sObjectType + ' records. Operation: ' + req?.operation;
  }
}
```

## Methods

### `processPreDml`

Defines logic to be run immediately before a DML operation. The `Dml.Request` object includes contextual information about the operation to be processed. See the [`Dml.Request`](./The-Dml.Request-Class) class for the full list of parameters.

- `void processPreDml(Dml.Request request)`

### `processPostDml`

Defines logic to be run immediately before a DML operation. The `Dml.Request` object includes contextual information about the operation to be processed. See the [`Dml.Request`](./The-Dml.Request-Class) class for the full list of parameters.

Also includes a `List<Object>`, which represents the Database results (ie., `Database.SaveResult`, `Database.DeleteResult`, `Database.UpsertResult`, etc) produced by the DML operation. Since these objects do not share a common interface, the return type must be a generic `List<Object>`. 

Depending on your use case, you may need to explicitly cast the results to the appropriate type based on the `operation` being processed:

<table>
  <tr>
    <th>DML Operation</th>
    <th>Database Result Type</th>
  </tr>
  <tr>
    <td><code>DO_CONVERT</code></td>
    <td><code>Database.ConvertResult</code></td>
  </tr>
  <tr>
    <td><code>DO_INSERT</code>, <code>DO_PUBLISH</code>, <code>DO_UPDATE</code></td>
    <td><code>Database.SaveResult</code></td>
  </tr>
  <tr>
    <td><code>DO_PURGE</code></td>
    <td><code>Database.EmptyRecycleBinResult</code></td>
  </tr>
  <tr>
    <td><code>DO_UNDELETE</code></td>
    <td><code>Database.UndeleteResult</code></td>
  </tr>
  <tr>
    <td><code>DO_UPSERT</code></td>
    <td><code>Database.UpsertResult</code></td>
  </tr>
</table>

- `void processPostDml(Dml.Request request, List<Object> databaseResults)`