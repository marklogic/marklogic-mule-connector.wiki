## Overview ##

For each operation in the project, there are [example flows](../tree/master/examples/) with documentation included.

## Using the built-in examples ##

After building, in order to use the connector, create a new, empty Mule project in Anypoint Studio with:

* File &rarr; New &rarr; Mule Project

You're now ready to install the Connector as a Maven dependency for your project.  Right- or Ctrl-click on your project name in the Package Explorer.

To do this in the editor, use these screenshots as a guide, making sure to add the Connector jar as a local dependency:

![Add Maven Dependency](../raw/master/images/mule-add-dependency.png)

Use "Install a local dependency", and add the Connector .jar file from the *target/* directory on your filesystem.

<img src="../raw/master/images/add-dependency-local.png" alt="Add local Maven Dependency"></img>

You can optionally or alternatively add this dependency as an Artifact Definition:

```
<dependency>
 <groupId>com.marklogic</groupId>
  <artifactId>marklogic-mule-connector</artifactId>
  <version>1.0.0</version>
</dependency>
```

*Important Note*: For version 1.0.0, you may need to install additional dependencies and update the list of Maven repositories.  For example, in the MarkLogic Java API and Data Movement SDK libraries, the current okhttp-digest library version is 1.15.  Several developers working on this project have needed to additionally include 1.16 in the Mule project dependencies while using Anypoint Studio.  To find it, the JCenter repository needed adding to the pom.xml under the Mule project tree.  

```
<repository>
  <id>jcenter</id>
  <url>http://jcenter.bintray.com</url>
</repository>
```
After the repository is added, use the "Add Maven Dependency" approach as described above add okhttp-1.16 libraries (or edit the pom.xml file):

```
<dependency>
  <groupId>com.burgstaller</groupId>
  <artifactId>okhttp-digest</artifactId>
  <version>1.16</version>
</dependency>
``` 
### Using the Connector ###

In Anypoint Studio, once the Connector dependency is added, it should show up in the Mule Pallet at top right.
  
<img src="../raw/master/images/marklogic-palette.png" alt="Add local Maven Dependency"></img>

Operations listed at right can then be clicked and dragged to the visual flow designer for integration with other components and connectors.  Once placed on the designer view, click the icon of the operation you selected, and begin configuring it on the tab below.