This interface defines logic to be run just before, and/or just after DML operations are run.

You can use this for logging, or other specialized use cases.

Read more about how this plugin works [**here**](./Plugin:-Dml.PreAndPostProcessor)

The interface contains two required methods:

- `void processPreDml(Dml.Request request)`
- `void processPostDml(Dml.Request request, List<Object> databaseResults)`

The `processPreDml` method is called just _before_ processing DML; `processPostDml` is called just _after_ processing DML.

Both methods include a `Dml.Request` parameter, which includes information about the DML operation, including the records being processed, the type of DML operation, any special behavior - like `allOrNone`, whether the request will be processed via mocks, and more. See the [`Dml.Request`](#the-dmlrequest-class) class for the full list of parameters.

The `processPostDml` also includes a `List<Object>`, which represents the Database results (ie., `Database.SaveResult`, `Database.DeleteResult`, `Database.UpsertResult`, etc) produced by the DML operation. Since these objects do not share a common interface, the return type must be a generic `List<Object>`. You can cast the results to the appropriate type based on the `operation` being processed:

<table width="100%" style="margin: 0px;">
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

Example:

```java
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