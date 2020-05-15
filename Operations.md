## Operation Documentation ##

See the current <a href="../tree/master/doc/technical-reference/">Technical Reference</a> generated API docs for a detailed list of operations and parameters.  Refer to those as the canonical source for the inputs, outputs, and parameters for each operation, as this page is more for an easier-to-read overview.

## Included Operations ##

Operations include:

* importDocs
  *  Used by Mule flows to ingest JSON, XML, text, or binary content into MarkLogic. Returns a JSON string representing a DMSDK jobID.

* queryDocs
  *  Used by Mule flows to synchronously query JSON, XML, text, or binary content, for downstream flow processing. No consistent snapshot, point-in-time capabilities exist here. If that is needed, use exportDocs. Returns documents from the database as persisted in MarkLogic.

* exportDocs
  *  Used by Mule flows to asynchronously query JSON, XML, text, or binary content, for downstream flow processing, via DMSDK. Consistent snapshot capability exists here. Returns documents from the database as persisted in MarkLogic.

* deleteDocs
  *  Used by Mule flows to query JSON, XML, text, or binary content, for deletion on the MarkLogic Server, via [DMSDK DeleteListener](https://docs.marklogic.com/javadoc/client/com/marklogic/client/datamovement/DeleteListener.html). Returns a JSON object showing the number of documents deleted.

* getJobReport (deprecated as of version 1.1.1)
  * Automatically fetches the current running DMSDK jobID to return a JSON object that reports the current job ID status.  Returns a JSON object based on the contents of a <a href="https://docs.marklogic.com/javadoc/client/com/marklogic/client/datamovement/JobReport.html">DMSDK JobReport</a>.
  *  Deprecation note: as a <a href="../Best-Practices">best practice</a>, it is instead recommended to use <a href="https://docs.mulesoft.com/mule-runtime/4.3/batch-processing-concept">MuleSoft's built-in batch processing</a>, which processes job reports in a similar way to DMSDK. See the <a href="/marklogic-community/marklogic-mule-connector/tree/master/examples/importDocs/batch">importDocs batch flow</a> for example usage.

* retrieveInfo
  *  Simply echoes back Mule runtime to MarkLogic connection information.

## Operation Examples ##

For most operations in the Connector, there are <a href="../Example-Flows">example flows</a> with documentation included.

### Connection Parameters ###

||Parameter|Required?|Default Value (if no value provided)|Data Type|Notes and Usage|
|--- |--- |--- |--- |--- |--- |
|1|hostname|Required|localhost|String|The hostname against which operations should run.|
|2|port|Required|8010|int|The app server port against which operations should run.|
|3|database|Optional|null|String|The MarkLogic database name (i.e., the string name resulting from a xdmp:database-name() call), against which operations should run. If not supplied or left as null, the database will be determined automatically by the app server port being called.e.g.: Documents, data-hub-STAGING|
|4|username|Required|admin|String|The named user.|
|5|password|Required|admin|String|The named user's password.|
|6|authenticationType|Required|digest|String|Possible values are: digest, basic, certificate.|
|7|sslContext|Optional|null|String|Currently unsupported in version 1.0.0.|
|8|kerberosExternalName|Optional|null|String|Currently unsupported.|
|9|connectionId|Required|testConfig-223efe|String|An identifier used for the Mulesoft Connector to keep state of its connection to MarkLogic. Also set on the Connector configuration parameters (see below).|

### Configuration Parameters ###

||Parameter|Required?|Default Value (if no value provided)|Data Type|Notes and Usage|
|--- |--- |--- |--- |--- |--- |
|1|configId|Required|testConfig-223efe|String|An identifier used for the Mulesoft Connector to keep state of its connection to MarkLogic.|
|2|threadCount|Required|4|String (later cast to Integer)|The thread count passed to DMSDK, representing the number of parallel processing threads.|
|3|batchSize|Required|100|String (later cast to Integer)|The batch size passed to DMSDK, representing the number of documents processed within a batch.|
|4|secondsBeforeFlush|Required|2|String (later cast to Integer)|The number of seconds before DMSDK automatically flushes the current batch if not yet filled to the specified batchSize configurable.|
|5|serverTransform|Optional|null|String|The name of an already registered and deployed MarkLogic server-side Javascript, XQuery, or XSLT module.e.g. (for Data Hub Framework input flows): ml:sjsInputFlow (SJS), ml:inputFlow (XQuery)|
|6|serverTransformParams|Optional|null|String (later cast to String[] array)|A comma-separated list of alternating transform parameter names and transform parameter values.Inspired by MLCP usage pattern for expressing server transform parameters with command -transform_param. e.g. (for Data Hub Framework input flows): entity-name,Employees,flow-name,loadEmployees|
|7|jobName|Required|myJobName|String|The job name used by DMSDK to track the job.|

### importDocs Operation Parameters ###

* Returns a String of the jobId of the DMSDK batch job. e.g.:
* ```"59903224-c3db-46d8-9881-d24952131b4d"```

||Input Parameter|Required?|Default Value (if no value provided)|Data Type|Notes and Usage|
|--- |--- |--- |--- |--- |--- |
|1|docPayloads|Required|#[payload]|java.io.InputStream|The DataWeave notation indicating the document payload (XML, JSON, Text, Binary)|
|2|outputCollections|Optional|null|String (later cast to String[] array)|A comma-separated list of collections.Inspired by MLCP usage pattern for expressing the collections where processed documents will be logically grouped.If kept as null, documents will be persisted without any collections.|
|3|outputPermissions|Optional|rest-reader,read,rest-writer,update|String (later cast to String[] array)|A comma-separated list of alternating roles and capabilities.Inspired by MLCP usage pattern for expressing document permissions.By default, DMSDK persists all documents with rest-reader read, and rest-writer update permissions. If the non-default value (over and beyond these two permissions) is provided, they are considered additive to the rest-reader read, and rest-writer update permissions.|
|4|outputQuality|Optional|1|String (later cast to Integer)|The quality to use when persisting documents.|
|5|outputUriPrefix|Optional|/|String|The URI prefix, used to prepend and concatenate the document basename (which is passed in as a parameter on the importDocs method).|
|6|outputUriSuffix|Optional|.json|String|The URI suffix, used to append and concatenate to the document basename (which is passed in as a parameter on the importDocs method).|
|7|generateOutputUriBasename|Optional|true|Boolean|Inspired by MLCP -generate_uri. Creates a document basename based on a UUID, to be combined with the outputUriPrefix and outputUriSuffix, if populated.This is an alternative to having to pass in a basename parameter on the importDocs method.|
|8|basenameUri|Optional|null|String|The file basename to be used for persistence in MarkLogic, usually derived from a value from within the payload. Different than the UUID produced from generateOutputUriBasename.|
|9|temporalCollection|Optional|null|String|The temporal collection URI to be used for bitemporal peristence in MarkLogic.|

### getJobReport Operation Parameters ###

* Returns a JSON representation of the DMSDK JobReport, e.g.:
<pre>{
  "importResults": [
   {
    "jobID": "59903224-c3db-46d8-9881-d24952131b4d",
    "jobOutcome": "successful",
    "successfulBatches": 2,
    "successfulEvents": 100,
    "failedBatches": 0,
    "failedEvents": 0,
    "jobName": "test-import",
    "jobStartTime": "2019-04-22T00:00:01Z",
    "jobEndTime": "2019-04-22T00:00:11Z",
    "jobReportTime": "2019-04-22T00:00:12Z",
   }
  ],
  "exportResults": []
 }</pre>
 
||Input Parameter|Required?|Default Value (if no value provided)|Data Type|Notes and Usage|
|--- |--- |--- |--- |--- |--- |
|1|No parameters required|N/A|N/A|N/A|N/A|
