# Examples

## Example 1. Simple audit with carbon log output
```
 <!--  In sequence -->
 	<audit>
		<businessProcess id="5423">
			<name value="Consulta Demanda Por ID Abreviada"/>
			<description value="Consulta Demanda Por ID Abreviada"/>
		</businessProcess>
	</audit>

<!--  Out sequence -->
 	<audit>
		<businessProcess  closeWithStatus="OK"/>
                <serialize target="auditLog" media-type="xml"/>
	</audit>

         <log level="custom">
            <property name="audit" expression="$ctx:auditLog"/>
         </log>
	
<!--  Fault Sequence -->	
 	<audit>
		<businessProcess  closeWithStatus="ERROR"/>
                <serialize target="auditLog" media-type="xml"/>
	</audit>
         <log level="custom">
            <property name="audit" expression="$ctx:auditLog"/>
         </log>

```
## Example 2, Detailed audit of a simple proxy with carbon log output
```
 <!--  In sequence -->
	<audit>
		<businessProcess id="5423">
			<name value="Consulta Demanda Por ID Abreviada"/>
			<description value="Consulta Demanda Por ID Abreviada"/>
		</businessProcess>
		<receiveTask>
		   <name value="WS consulta demanda por id Abreviada"/>
		   <webService>
		  	 <endPoint value="gov:/intersae/ProxyConsultaDemandaPorIDEP.xml"/>
		  	 <operation value="consultaDemandaPorID"/>
		   	 <msgRequest capture="true"/>  
		   </webService>
		</receiveTask>
	</audit>
	
	<!--  Out sequence -->
	<audit>
		<businessProcess closeWithStatus="OK" cascadeClose="true" captureMsg="true">
		</businessProcess>
                <serialize target="auditLog" media-type="xml"/>
	</audit>

         <log level="custom">
            <property name="audit" expression="$ctx:auditLog"/>
         </log>

    <!--  Fault Sequence -->	
 	<audit>
		<businessProcess  closeWithStatus="ERROR" cascadeClose="true" captureMsg="true"/>
                <serialize target="auditLog" media-type="xml"/>
	</audit>

         <log level="custom">
            <property name="audit" expression="$ctx:auditLog"/>
         </log>
```
## Example 3 .- orquestation:
1.   validate the msg
1.   call external WS 1
1.   call external WS 2
```
	<!--  In sequence -->
	<audit>
		<businessProcess id="5423">
			<name value="Consulta Demanda Por ID Abreviada"/>
			<description value="Consulta Demanda Por ID Abreviada"/>
		</businessProcess>
		<receiveTask>
		   <name value="WS consulta demanda por id Abreviada"/>
		   <webService>
		  	 <endPoint value="gov:/intersae/ProxyConsultaDemandaPorIDEP.xml"/>
		  	 <operation value="consultaDemandaPorID"/>
		   	 <msgRequest capture="true"/>  
		   </webService>
		</receiveTask>
	</audit>

   <!-- before validation  -->
	<audit>
		<task id="validation">
			<name value="In msg validation"/>
		</task>
	</audit>
	
	<!--  if validation OK -->
	<audit>
		<task id="validation" closeWithStatus="OK"/>
	</audit>
	
	<!--  before call WS 1 -->
	
	<audit>
		<sendTask id="callWSValidarHermes">
			<name value="Invocación Validar Hermes"/>
			<webService>
		  	 	<endPoint value="gov:/intersae/HermesEP.xml"/>
		  	 	<operation value="validar"/>
		   	 	<msgRequest capture="true"/>  
		   	</webService>
		</sendTask>
	</audit>
<!--  if ws response OK -->
	<audit>
		<sendTask id="callWSValidarHermes" closeWithStatus="OK" captureMsg="true"/>
	</audit>

	<!--  before call WS 2 -->
	
	<audit>
		<sendTask id="callWSConsultaDemandaPorID">
			<name value="Consulta Demanda Por ID"/>
			<webService>
		  	 	<endPoint value="gov:/intersae/HermesEP.xml"/>
		  	 	<operation value="consultaDemandaPorID"/>
		   	 	<msgRequest capture="true"/>  
		   	</webService>
		</sendTask>
	</audit>
<!--  if ws response OK -->
	<audit>
		<sendTask id="callWSConsultaDemandaPorID" closeWithStatus="OK" captureMsg="true"/>
	</audit>
	
		<!--  Out sequence -->
	<audit>
		<businessProcess closeWithStatus="OK" cascadeClose="true" captureMsg="true">
		</businessProcess>
	</audit>

    <!--  Fault Sequence -->	
 	<audit>
		<businessProcess  closeWithStatus="ERROR" cascadeClose="true" captureMsg="true"/>
		<serialize store="errorMSGqueue"/>
	</audit>
	
```

## Example 5: Detailed audit (JSON) of a simple proxy + Dead Letter Channel (XML). Output in stores
```
<?xml version="1.0" encoding="UTF-8"?>
<proxy xmlns="http://ws.apache.org/ns/synapse"
       name="prueba"
       transports="https,http"
       statistics="disable"
       trace="enable"
       startOnLoad="true">
   <target>
      <inSequence>
         <audit>
            <businessProcess id="52">
               <name value="Consulta Demanda Por ID Abreviada"/>
               <description value="Consulta Demanda Por ID Abreviada"/>
            </businessProcess>
            <receiveTask id="ProxyPruebas" new="true">
               <webService>
                  <msgRequest capture="true"/>
               </webService>
            </receiveTask>
             <sendTask id="callWSConsultaDemandaPorID" new="true">
               <name value="Consulta Demanda Por ID"/>
               <webService>
                  <endPoint value="gov:/intersae/HermesEP.xml"/>
                  <operation value="consultaDemandaPorID"/>
                  <msgRequest capture="true"/>
               </webService>
            </sendTask>
         </audit>
      </inSequence>
      <outSequence>
         <audit>
            <businessProcess closeWithStatus="OK" cascadeClose="true" captureMsg="true"/>
            <serialize store="audit_store" media-type="json"/>
         </audit>
         <send/>
      </outSequence>
      <faultSequence>
         <makefault version="soap11">
            <code xmlns:tns="http://www.w3.org/2003/05/soap-envelope" value="tns:Receiver"/>
            <reason expression="get-property('ERROR_MESSAGE')"/>
         </makefault>
         <audit>
            <businessProcess closeWithStatus="ERROR" cascadeClose="true" captureMsg="true"/>
            <serialize store="dead_letter_channel" />
         </audit>
         <respond/>
      </faultSequence>
      <endpoint>
         <address uri="http://usuario-laptop7:8280/services/echo"/>
      </endpoint>
   </target>
   <publishWSDL uri="http://usuario-laptop7:8280/services/echo?wsdl"/>
   <enableSec/>
   <policy key="conf:/repository/axis2/service-groups/prueba/services/prueba/policies/UTOverTransport"/>
   <description/>
</proxy>
         
```                       

## Example 6. Detailed audit (XML) of a simple proxy with BAM integration + Dead Letter Channel (XML) in store

1 -> Serialize audit to a variable.
2 -> include that variable in a BAM Streams Configuration
3 -> BAM agent

```
<?xml version="1.0" encoding="UTF-8"?>
<proxy xmlns="http://ws.apache.org/ns/synapse"
       name="prueba"
       transports="https,http"
       statistics="disable"
       trace="enable"
       startOnLoad="true">
   <target>
      <inSequence>
         <property name="AUDIT_MEDIATOR_DISABLED" value="true"/>
         <audit>
            <businessProcess id="52">
               <name value="Consulta Demanda Por ID Abreviada"/>
               <description value="Consulta Demanda Por ID Abreviada"/>
            </businessProcess>
            <receiveTask id="ProxyPruebas" new="true">
               <webService>
                  <msgRequest capture="true"/>
               </webService>
            </receiveTask>
            <sendTask id="callWSConsultaDemandaPorID" new="true">
               <name value="Consulta Demanda Por ID"/>
               <webService>
                  <msgRequest capture="true"/>
               </webService>
            </sendTask>
         </audit>
      </inSequence>
      <outSequence>
         <audit>
            <businessProcess closeWithStatus="OK" cascadeClose="true" captureMsg="true">
               <status value="OK"/>
            </businessProcess>
            <serialize target="audit" media-type="xml"/>
         </audit>
         <bam>
            <serverProfile name="BAMDes">
               <streamConfig name="auditStream" version="1.0.0"/>
            </serverProfile>
         </bam>
         <send/>
      </outSequence>
      <faultSequence>
         <makefault version="soap11">
            <code xmlns:tns="http://www.w3.org/2003/05/soap-envelope" value="tns:Receiver"/>
            <reason expression="get-property('ERROR_MESSAGE')"/>
         </makefault>
         <audit>
            <businessProcess closeWithStatus="ERROR" cascadeClose="true" captureMsg="true"/>
            <serialize target="audit" store="dead_letter_channel" media-type="xml"/>
         </audit>
         <bam>
            <serverProfile name="BAMDes">
               <streamConfig name="auditStream" version="1.0.0"/>
            </serverProfile>
         </bam>
         <respond/>
      </faultSequence>
      <endpoint>
         <address uri="http://usuario-laptop7:8280/services/echo"/>
      </endpoint>
   </target>
   <publishWSDL uri="http://usuario-laptop7:8280/services/echo?wsdl"/>
   <parameter name="ScenarioID">scenario1</parameter>
   <enableSec/>
   <policy key="conf:/repository/axis2/service-groups/prueba/services/prueba/policies/UTOverTransport"/>
   <description/>
</proxy>
                                
```


## XML Result example
```	
<?xml version="1.0" encoding="UTF-8"?>
<int:businessProcessAudit version="0"
	xmlns:int="urn:org:codigolibre:businessprocessaudit:type:v1.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="urn:org:codigolibre:businessprocessaudit:type:v1.0.0 ../src/main/resources/businessProcessAudit.xsd ">
	<int:id>5024</int:id>
	<int:name>Consulta Demanda Por ID</int:name>
	<int:description>Proceso de Consulta Demanda Por ID</int:description>
	<int:startTime>2001-12-31T12:00:00</int:startTime>
	<int:endTime>2001-12-31T12:00:00</int:endTime>
	<int:status>OK</int:status>
	<int:activities>
		<int:receiveTaskAudit>
			<int:id>WSConsultaDemandaPorID</int:id>
			<int:name>WSConsultaDemandaPorID</int:name>
			<int:description>WSConsultaDemandaPorID</int:description>
			<int:startTime>2001-12-31T12:00:00</int:startTime>
			<int:endTime>2001-12-31T12:00:00</int:endTime>
			<int:status>OK</int:status>
			<int:webServiceAudit>
				<int:endPoint>gov:/intersaeEndpoint/WSConsultaDemandaPorID_BUS_EP.xml</int:endPoint>
				<int:operation>consultademandaporip</int:operation>
				<int:type>sincrono</int:type>
				<int:idMsg>jadjkljkljkljkljklsdfjkl</int:idMsg>
				<int:msgRequest>XML</int:msgRequest>
				<int:msgResponse>XML</int:msgResponse>
				<int:ipClient>10.240.240.240</int:ipClient>
				<int:hostClient>host</int:hostClient>
				<int:idClient>usuariopruebas1</int:idClient>
				<int:ipServer>10.240.240.241</int:ipServer>
				<int:hostServer>desesb1</int:hostServer>
			</int:webServiceAudit>
		</int:receiveTaskAudit>
		<int:taskAudit>
			<int:id>ValidaciónMsgEntrada</int:id>
			<int:name>ValidaciónMsgEntrada</int:name>
			<int:description>Validación Msg Entrada</int:description>
			<int:startTime>2001-12-31T12:00:00</int:startTime>
			<int:endTime>2001-12-31T12:00:00</int:endTime>
			<int:status>OK</int:status>
			<int:inputParams>
				<int:param name="petición">xml_a_validar</int:param>
			</int:inputParams>
		</int:taskAudit>
		<int:sendTaskAudit>
			<int:id>sendVAlidarHermes1</int:id>
			<int:name>validar hermers</int:name>
			<int:description>llamada a hermes para obtener el id del usuario</int:description>
			<int:startTime>2001-12-31T12:00:00</int:startTime>
			<int:endTime>2001-12-31T12:00:00</int:endTime>
			<int:status>OK</int:status>
			<int:inputParams>
				<int:param name="idUsuariohermes">sicas</int:param>
			</int:inputParams>
			<int:outputParams>
				<int:param name="idHermes">212331223</int:param>
			</int:outputParams>
			<int:webServiceAudit>
				<int:endPoint>gov:/intersaeEndpoints/hermesEP.xml</int:endPoint>
				<int:operation>validar</int:operation>
				<int:type>sincrono</int:type>
				<int:idMsg>jadjkljkljkljkljklsdfjkl</int:idMsg>
				<int:msgRequest>xml_req</int:msgRequest>
				<int:msgResponse>xml_resp</int:msgResponse>
				<int:ipClient>10.240.240.240</int:ipClient>
				<int:hostClient>desesb</int:hostClient>
				<int:idClient></int:idClient>
				<int:ipServer>10.240.240.220</int:ipServer>
				<int:hostServer>hermeshost</int:hostServer>
			</int:webServiceAudit>
		</int:sendTaskAudit>

		<int:sendTaskAudit>
			<int:id>send Consulta Demanda por ID Hermes1</int:id>
			<int:name>Consulta Demanda por ID Hermes</int:name>
			<int:description>llamada a hermes para obtener las demandas del usuario</int:description>
			<int:startTime>2001-12-31T12:00:00</int:startTime>
			<int:endTime>2001-12-31T12:00:00</int:endTime>
			<int:status>OK</int:status>
			<int:inputParams>
				<int:param name="idHermes">212331223</int:param>
			</int:inputParams>
			<int:webServiceAudit>
				<int:endPoint>gov:/intersaeEndpoints/hermesEP.xml</int:endPoint>
				<int:operation>consultademandaporid</int:operation>
				<int:type>sincrono</int:type>
				<int:idMsg>jadjkljkljkljkljklsdfjkl</int:idMsg>
				<int:msgRequest>xml_req</int:msgRequest>
				<int:msgResponse>xml_resp</int:msgResponse>
				<int:ipClient>10.240.240.240</int:ipClient>
				<int:hostClient>desesb</int:hostClient>
				<int:idClient></int:idClient>
				<int:ipServer>10.240.240.220</int:ipServer>
				<int:hostServer>hermeshost</int:hostServer>
			</int:webServiceAudit>
		</int:sendTaskAudit>
	</int:activities>
</int:businessProcessAudit>
```