# Goal

Provide a xml/json that collects business process execution.

# Applications

* Audit and system logs.
* Common data model to facilitate the implementation of EIPs as Dead Letter Pattern channel, invalid message channel.
* Process coordination, etc.

# Works performed

* Definition of XML, using as a basis BPMN. See businessProcessAudit.xsd for a description of xml
* Created a mediator for wso2 esb, to facilitate the generation of XML audit within the ESB, Project AuditMediator

# Future works

UI for easy editing of tags within Proxies and Sequences
