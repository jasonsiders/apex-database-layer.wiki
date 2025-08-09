This plugin leverages the [Plugin Framework] to automatically logs details about your DML and SOQL operations, via _Nebula Logger_.

[Nebula Logger](https://github.com/jongpie/NebulaLogger/tree/main) is a popular logging framework for Salesforce. Like Apex Database Layer, it's free, and open-source. 

## Getting Started

### Prerequisites
To use this plugin, you must have the most recent version of [Apex Database Layer](https://github.com/jasonsiders/apex-database-layer) and [Nebula Logger](https://github.com/jongpie/NebulaLogger/tree/main) installed.

### Installation

If you're using both the latest & unmanaged versions of [Apex Database Layer](https://github.com/jasonsiders/apex-database-layer) and [Nebula Logger](https://github.com/jongpie/NebulaLogger/tree/main) installed, you may install this plugin as an unlocked package.

First, locate the latest version of the plugin package, called `nebula-logger-plugin@latest` in [`sfdx-project.json`](https://github.com/jasonsiders/apex-database-layer/blob/main/sfdx-project.json):

```sh
sf package install --package <<package_version_id>> --wait 10
```

**Note:** If you are using a managed version of _Apex Database Layer_ and/or _Nebula Logger_, you won't be able to formally install the package. Instead, manually copy the contents of these two Apex Classes in your desired environment:

- [`DatabaseLayerNebulaLoggerAdapter.cls`](https://github.com/jasonsiders/apex-database-layer/blob/main/plugins/nebula-logger/source/classes/DatabaseLayerNebulaLoggerAdapter.cls)
- [`DatabaseLayerNebulaLoggerAdapterTest.cls`](https://github.com/jasonsiders/apex-database-layer/blob/main/plugins/nebula-logger/source/classes/DatabaseLayerNebulaLoggerAdapterTest.cls))

### Setup

Once installed, navigate to `Setup > Custom Metadata > Database Layer Settings`. If a record already exists, use that record. Else, create a new record, called "Default". 

Set the Custom Metadata record's _DML: Pre & Post Processor_ and _SOQL: Pre & Post Processor_ fields to be the name of the Apex class: `DatabaseLayerNebulaLoggerAdapter`:

<img width="1178" height="439" alt="image" src="https://github.com/user-attachments/assets/db8a5ed1-453f-4c91-bf88-d4c911579669" />

**Note:** Once configured, this custom metadata record won't be altered by upgrading the _Apex Database Layer_ package, or the plugin package itself. 

---

## Usage

### DML Logging
Just before a DML operation is processed, the plugin will issue a `FINEST` log entry summarizing the action that's about to take place. 
- The [`Dml.Request`](./The-Dml.Request-Class) is serialized and shown in the message body
- The records being operated on are shown in the `Related Records` tab

<img width="1400" height="612" alt="image" src="https://github.com/user-attachments/assets/d9e8cfd1-5f87-4a0e-ad60-abe0593902fe" />
<img width="1400" height="609" alt="image" src="https://github.com/user-attachments/assets/04beeed6-ddbf-476e-84ee-2aaf3a029a9a" />

After a DML operation is processed, the plugin issues another `FINEST` log entry summarizing the action that took place. 

- The [`Dml.Request`](./The-Dml.Request-Class) is serialized and shown in the message body
- The records that were operated on are shown in the `Related Records` tab
- The relevant database result objects (ex., `Database.SaveResult`) are shown in the `Related Records` tab

<img width="1400" height="606" alt="image" src="https://github.com/user-attachments/assets/f4f18658-2021-4d14-941d-30394a984ba3" />
<img width="1402" height="705" alt="image" src="https://github.com/user-attachments/assets/975e8713-9300-41f3-be4d-0b8b276f2e89" />

In the event of an uncaught exception that is thrown during a DML operation, an `ERROR` log entry is issued:

- The `Exception` message is shown in the message body
- The [`Dml.Request`](./The-Dml.Request-Class) is serialized and shown in the message body
- The records that were operated on are shown in the `Related Records` tab

<img width="1403" height="534" alt="image" src="https://github.com/user-attachments/assets/9c3ff70f-e955-4b5c-bd49-b8cabdf3a5dd" />

### SOQL Logging

## Considerations