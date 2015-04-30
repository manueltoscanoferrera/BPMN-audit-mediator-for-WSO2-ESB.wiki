# Goal

Provide a xml/json that collects business process execution, so allow us know if everything went right or wrong, what activities have taken place ?, how long have taken something ?, failed ?. Giving the possibility to include information that allows us to perform a forensic analysis of the business process or even reactivate it if necessary.

# Applications

* Audit and system logs.
* Common data model to facilitate the implementation of EIPs as Dead Letter Pattern channel, invalid message channel.
* Process coordination, etc.

# Works performed

* Definition of XML, using as a basis BPMN. See businessProcessAudit.xsd for a description of xml
* Created a mediator for wso2 esb, to facilitate the generation of XML audit within the ESB, Project AuditMediator

# Future works

UI for easy editing of tags within Proxies and Sequences