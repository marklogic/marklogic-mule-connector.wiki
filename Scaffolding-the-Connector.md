### Generating the Skeletal Code ###

*N.B.: Scaffolding new Connector code is probably not necessary unless you're starting from scratch. If not, feel free to skip to "Using the Connector".*

The skeleton of the Connector code comes from scaffolding from a Maven archetype:

```
mvn archetype:generate
  -DarchetypeCatalog=http://repository.mulesoft.org/releases/
  -DarchetypeGroupId=org.mule.extensions
  -DarchetypeArtifactId=mule-extensions-archetype
  -DarchetypeVersion=1.1.0
  -DgroupId=com.marklogic
  -DartifactId=marklogic-mule-connector
  -Dversion=1.0.0
  -Dpackage=com.marklogic.mule.extension.connector
  -DextensionName=MarkLogicConnector
```
This bootstraps and auto-generates a few classes needed for a Mulesoft Connector.  It also provides a few test classes, which use Surefire for reporting.

The important classes that get generated are: 

* MarkLogicConnectionProvider: class exists to manage the connections to MarkLogic.  Works in conjunction with the MarkLogicConnection class.
* MarkLogicOperations: class defines all operations to/from MarkLogic.  Individual methods in this class become callable within Mule flows.
* MarkLogicConfiguration: class used to define all configurations and parameterization used in connections.
* MarkLogicOperationsTestCase: class used to define tests. Works in conjunction with *src/test/resources/test-mule-config.xml*.

Once your classes are defined, build and test with `mvn -X clean install`.  In order for the tests to succeed, populate *src/test/resources/automation-credentials.properties* with your username, password, and MarkLogic host details.  If you wish to skip testing, run `mvn -X clean install -DskipTests`.

Successful JAR file builds of the Connector, including generated HTML documentation for the Connector, are placed into the *target/* directory.

### Tests ###

Surefire tests defined in MarkLogicOperationsTestCase and test-mule-config.xml will run during the Maven build and install process.  If tests fail, Surfire produces plain text and XML report outputs in the *target/* directory.

There is a simple test of static JSON content for each defined operation.

### Operations ###

Current operations include:

* importDocs
  *  Used by Mule flows to ingest JSON, XML, text, or binary content into MarkLogic. Returns a DMSDK jobID.
  * See "importDocs Operation Parameters" below for more details.
* getJobReport
  * Automatically fetches the current running DMSDK jobID to return a JSON object that reports the current job ID status.  This will return a JSON object based on the contents of a <a href="https://docs.marklogic.com/javadoc/client/com/marklogic/client/datamovement/JobReport.html">DMSDK JobReport</a>.  Prior to the end of the batch, the JSON object report simply echoes the jobID.
  * * See "getJobReport Operation Parameters" below for more details.
* retrieveInfo
  *  Simply echoes back Mule to MarkLogic connection information.

For each operation in the project, there are <a href="../tree/master/examples/">example flows</a> with documentation included.  Also included is a guide on how to build your first empty flow.