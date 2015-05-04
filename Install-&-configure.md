## Compile
```
maven clean package
```

## Deploy 
```
Copy target/audit-mediator-1.0.jar to $ESB_HOME/repository/components/dropins
```

## Configuration


### Logger 

Edit $ESB_HOME/repository/conf/log4j.properties and include:
```
log4j.logger.org.codigolibre.auditbpmn.wso2mediator=INFO, CARBON_CONSOLE, CARBON_LOGFILE, CARBON_MEMORY, CARBON_SYS_LOG, ERROR_LOGFILE
```

### Disable the component within the proxy / sequences by property.
```
<property name="AUDIT_MEDIATOR_DISABLED" value="true"/>
```

###  Disable the automatic capture of fields within the tags  jmsService and webService within the proxy / sequences by property
```
 <property name="AUDIT_MEDIATOR_DISABLED_JMS_WS_PARAM_CAPTURE" value="true"/>
```