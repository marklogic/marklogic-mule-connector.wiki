## AnyPoint Studio Says "can not recognize installed jdk 8"
First try: [https://support.mulesoft.com/s/article/Studio-7-does-not-recognise-correct-JDK-location-on-WIndows](https://support.mulesoft.com/s/article/Studio-7-does-not-recognise-correct-JDK-location-on-WIndows)

If still not working try: [https://forums.mulesoft.com/questions/86297/anypoint-studio-702-beta-can-not-recognize-install.html](https://forums.mulesoft.com/questions/86297/anypoint-studio-702-beta-can-not-recognize-install.html)

## When running a MuleSoft flow the MarkLogic components are not recognized
Ensure that you have the MarkLogic Mulesoft connector installed. You may have to remove the project from your workspace and then import the project into your workspace again if you imported initially before the connector was installed.

## The MuleSoft demo/example did not work when I tried it
Make sure you have updated the values for the automation-credentials.properties file. Pay particular attention to config.fileOutputPath.

## I made changes to the Connector but I do not see them reflected in AnyPoint Studio
Update the version of the connector in the connectors pom.xml file. Then update the pom.xml file of your MuleSoft project to ask specifically for the version with the version number you updated. AnyPoint Studio seems to sometimes pull the connector jar from a repo even when that jar is replaced locally in the maven repository.

## Do you have a good reference/tutorial for developing a MuleSoft Connector?
[https://docs.mulesoft.com/connector-devkit/3.9/](https://docs.mulesoft.com/connector-devkit/3.9/) 