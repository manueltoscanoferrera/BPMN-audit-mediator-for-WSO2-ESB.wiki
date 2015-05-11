To facilitate integration with the IDE and easy editing of XML tags belonging to Audit Mediator commanfs, it has created a scheme with the definition of the xml tags for Audit Mediator Commands
[Schema Audit Mediator Commands](https://github.com/manueltoscanoferrera/BPMN-audit-mediator-for-WSO2-ESB/blob/master/AuditMediator/src/main/resources/auditMediator.xsd)


## Eclipse IDE. Using XML content assist.

For eclipse ide, we can add the auditmediator.xsd to the XML catalog.

* Select “Window -> Preferences” to launch the Preferences dialog.
* Expand the “XML” heading and select “XML Catalog”.
* Add the file auditMediator.xsd

Now when you add an Adit Mediator Command to your xml from sequence/proxy , the XML content assist is available. (you may need to include the namespace to the tag audit)

```
<audit xmlns="http://ws.apache.org/ns/synapse">

</audit>
```

