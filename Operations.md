## Operation Documentation ##

See the current <a href="../tree/master/apidocs/">generated API docs</a> for a detailed list of operations and parameters.

## Included Operations ##

Operations include:

* importDocs (version 1.0.0)
  *  Used by Mule flows to ingest JSON, XML, text, or binary content into MarkLogic. Returns a DMSDK jobID.

* queryDocs (version 1.1.0)
  *  Used by Mule flows to query JSON, XML, text, or binary content, for downstream flow processing.

* deleteDocs (version 1.1.0)
  *  Used by Mule flows to query JSON, XML, text, or binary content, for deletion on the MarkLogic Server, via [DMSDK DeleteListener](https://docs.marklogic.com/javadoc/client/com/marklogic/client/datamovement/DeleteListener.html).

* getJobReport (version 1.0.0)
  * Automatically fetches the current running DMSDK jobID to return a JSON object that reports the current job ID status.  This will return a JSON object based on the contents of a <a href="https://docs.marklogic.com/javadoc/client/com/marklogic/client/datamovement/JobReport.html">DMSDK JobReport</a>.

* retrieveInfo (version 1.0.0)
  *  Simply echoes back Mule runtime to MarkLogic connection information.

For each operation in the project, there are <a href="../tree/master/examples/">example flows</a> with documentation included.