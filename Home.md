# Introduction

Goal is provide a **xml/json that collects business process execution**, so allow us know if everything went right or wrong?, what activities have taken place?, how long have taken something?, what messages have been exchanged, etc. Giving the possibility to include information that allows us to perform a forensic analysis of the business process or even reactivate it if necessary.

How to generate this in our WSO2 ESB projects? We can write the XML by hand within the sequences, but it's complicated and less than optimal. the ideal would be have a "mediator" in charge of performing this function in the most optimal way possible. This is the Mediator Audit. The Audit Mediator introduces new xml tags inspired by BPMN (TaskAudit, reveiveTaskAudit, sendTaskAudit,subProcessAudit, serialize, etc), to be used within the proxies and Sequences, which facilitates the generation of xml audit.
<div align="center">
<img src="https://raw.githubusercontent.com/manueltoscanoferrera/BPMN-audit-mediator-for-WSO2-ESB/master/AuditMediator/docs/AuditMediatorGeneral.png" width="100%" height="100%" />
</div>


# Applications

* Audit and system logs.
* Common data model to facilitate the implementation of EIPs as Dead Letter Pattern channel, invalid message channel, etc.
* Process coordination, etc.

# Works performed

* Definition of XML, using as a basis BPMN. See businessProcessAudit.xsd for a description of xml
* Created a mediator for wso2 esb, to facilitate the generation of XML audit within the ESB, Project AuditMediator. See audit_mediator_XML_interface.xml and auditMediator.xsd for a description of the Audit Mediator Xml commands.

# Future works

* UI for easy editing of tags within Proxies and Sequences. Note: XML code assist is possible by auditMediator.xsd
* Increase the number of BPMN tags supported (events, conversations, etc) and implementations (ftp, imap, cifs, etc) within the activities