# 4 Audit Mediator Control Variables

You can control the overall operation of the component Audit Mediator through two variables:

* **AUDIT_MEDIATOR_DISABLED** Disable the component within the proxy / sequences.
Example:
```
<inSequence>
   <property name="AUDIT_MEDIATOR_DISABLED" value="true"/
```

* **AUDIT_MEDIATOR_DISABLED_JMS_WS_PARAM_CAPTURE** Disable the automatic capture of fields within the tags  jmsService and webService within the proxy / sequences
Example:
```
<inSequence>
 <property name="AUDIT_MEDIATOR_DISABLED_JMS_WS_PARAM_CAPTURE" value="true"/>
```
