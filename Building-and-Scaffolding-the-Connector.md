### Generating the Skeletal Code ###

*N.B. #1: Building and/or scaffolding the code isn't necessary if you just wish to work with the latest version of the Connector, [which is available on the Anypoint Exchange](https://www.anypoint.mulesoft.com/exchange/com.marklogic/marklogic-mule-connector/).*

*N.B. #2: Scaffolding new Connector code is probably not necessary unless you're starting from scratch. If you wish to contribute to the project repository based on existing code, skip below to "Building the Code".*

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
This bootstraps and auto-generates a few classes needed for a MuleSoft Connector.  It also provides a few test classes, which use Surefire for reporting.

The important classes that get generated are: 

* MarkLogicConnectionProvider: class exists to manage the connections to MarkLogic.  Works in conjunction with the MarkLogicConnection class. Supports digest, basic, and certificate authentication.
* MarkLogicOperations: class defines all operations to/from MarkLogic.  Individual methods in this class become callable within Mule flows.
* MarkLogicConfiguration: class used to define all configurations and parameterization used in connections.
* MarkLogicOperationsTestCase: class used to define tests. Works in conjunction with *src/test/resources/test-mule-config.xml*.

### Building the Code ###

*Reminder: Building the code isn't necessary if you just wish to work with the latest version of the Connector, [which is available on the Anypoint Exchange](https://www.anypoint.mulesoft.com/exchange/com.marklogic/marklogic-mule-connector/).*

Whether you've cloned the latest code from the development branch of the repository, or you've scaffolded your own, once your classes and operations are defined, build and test with `mvn -X clean install`.  In order for the tests to succeed, populate *src/test/resources/automation-credentials.properties* with your username, password, and MarkLogic host details.  If you wish to skip testing, run `mvn -X clean install -DskipTests`.

Successful JAR file builds of the Connector, including generated HTML documentation for the Connector, are placed into the *target/* directory.

Alternatively, if you don't need a JAR, but instead just wish to build the included Connector demo application, see below at "Next Steps".

### Tests ###

Surefire tests defined in MarkLogicOperationsTestCase and test-mule-config.xml will run during the Maven build and install process.  If tests fail, Surefire produces plain text and XML report outputs in the *target/* directory.

There is a simple test of static JSON content for each defined operation.

### Next Steps ###

From this point, you can either: 

1. Install, build, and run the included demo flow, or...
2. Create a new, empty flow, and import the Connector as a dependency.

Instructions for both approaches are in the READMEs within <a href="../tree/master/demo/">the desired demo version</a>.