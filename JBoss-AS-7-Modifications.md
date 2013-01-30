## Which Version to use
Download and install JBoss AS 7.1.0.Final. 
You could use JBoss AS 7.1.1.Final, but there are [issues with the included JSF implementation] (https://issues.jboss.org/browse/AS7-4366), so you would have to replace the corresponding modules yourself.

## Modifications to Configuration

### Transaction Timeout
  To allow uploads of big sample files, increase the transaction timeout  
  <pre>
        &lt;subsystem xmlns="urn:jboss:domain:transactions:1.1"&gt;
            &lt;core-environment&gt;
                &lt;process-id&gt;
                    &lt;uuid/&gt;
                &lt;/process-id&gt;
            &lt;/core-environment&gt;
            &lt;recovery-environment socket-binding="txn-recovery-environment" status-socket-binding="txn-status-manager"/&gt;
            &lt;coordinator-environment default-timeout="1200"/&gt;
        &lt;/subsystem&gt;
  </pre>

### Deployment-Timeout
  Under &lt;subsystem xmlns="urn:jboss:domain:deployment-scanner:1.1"&gt; add the attribute deployment-timeout="300" to the deployment-scanner tag: 
  <pre>
   &lt;deployment-scanner path="deployments" relative-to="jboss.server.base.dir" scan-interval="5000" deployment-timeout="300"/&gt;
  </pre>

### http-parameters max count
  Some of the pages in Plato use big forms which can cause problems (exceptions) when they are validated. To   avoid this add following lines in standalone.xml after the &lt;extensions&gt;...&lt;/extensions&gt; part. 
  <pre>
      &lt;system-properties&gt;
        &lt;property name="org.apache.tomcat.util.http.Parameters.MAX_COUNT" value="10000"/&gt;
      &lt;/system-properties&gt;
  </pre>

### Picket Link 
In standalone.xml add the following security-domains to the &lt;subsystem xmlns="urn:jboss:domain:security:1.1"&gt;, &lt;security-domains&gt; . 
  <pre> 
                &lt;security-domain name="idp" cache-type="default"&gt;
                    &lt;authentication&gt;
                        &lt;login-module code="org.jboss.security.auth.spi.DatabaseServerLoginModule" flag="required"&gt;
                            &lt;module-option name="unauthenticatedIdentity" value="guest"/&gt;
                            &lt;module-option name="dsJndiName" value="java:jboss/datasources/idpDatasource"/&gt;
                            &lt;module-option name="principalsQuery" value="SELECT password FROM IdpUser WHERE username=? AND status='ACTIVE'"/&gt;
                            &lt;module-option name="rolesQuery" value="SELECT r.rolename as Role, 'Roles' as RoleGroup FROM IdpUser u, IdpUser_IdpRole ur, IdpRole r WHERE u.username=? and ur.user_id = u.id and ur.roles_id = r.id order by r.rolename"/&gt;
                            &lt;module-option name="hashAlgorithm" value="MD5"/&gt;
                            &lt;module-option name="hashEncoding" value="hex"/&gt;
                        &lt;/login-module&gt;
                    &lt;/authentication&gt;                
                &lt;/security-domain&gt;
                &lt;security-domain name="sp" cache-type="default"&gt;
                    &lt;authentication&gt;
                        &lt;login-module code="org.picketlink.identity.federation.bindings.jboss.auth.SAML2LoginModule" flag="required"/&gt;
                    &lt;/authentication&gt;
                &lt;/security-domain&gt;
</pre>


## Modules

### MySQL:
* Download [MySQL Connector/J] (http://dev.mysql.com/downloads/connector/j)
* Create a driver module as described in [Installing a JDBC driver as a module] (https://community.jboss.org/wiki/DataSourceConfigurationInAS7#Installing_a_JDBC_driver_as_a_module)

### Install and setup PicketLink 
* Go to the modules/org/picketlink/main directory and delete all jar files in it.
* Download Picketlink 2.1.4 jars for JBoss AS 7.1.x here: [picketlink-core-2.1.4.Final.jar](https://repository.jboss.org/nexus/content/groups/public/org/picketlink/picketlink-core/2.1.4.Final/picketlink-core-2.1.4.Final.jar) and 
[picketlink-jbas7-2.1.4.Final.jar](https://repository.jboss.org/nexus/content/groups/public/org/picketlink/distribution/picketlink-jbas7/2.1.4.Final/picketlink-jbas7-2.1.4.Final.jar)
* Copy both Picketlink 2.1.4 jars into modules/org/picketlink/main directory
* In modules/org/picketlink/main do the following changes to the module.xml file :
   <pre> 
&lt;module xmlns="urn:jboss:module:1.1" name="org.picketlink"&gt;
    &lt;resources&gt;
        &lt;resource-root path="picketlink-core-2.1.4.Final.jar"/&gt;
        &lt;resource-root path="picketlink-jbas7-2.1.4.Final.jar"/&gt;
    &lt;/resources&gt;
    &lt;dependencies&gt;
        &lt;module name="javax.api"/&gt;
        &lt;module name="javax.security.auth.message.api"/&gt;
        &lt;module name="javax.security.jacc.api"/&gt;
        &lt;module name="javax.transaction.api"/&gt;
        &lt;module name="javax.xml.bind.api"/&gt;
        &lt;module name="javax.xml.stream.api"/&gt;
        &lt;module name="javax.servlet.api"/&gt;
        &lt;module name="org.jboss.common-core"/&gt;
        &lt;module name="org.jboss.logging"/&gt;
        &lt;module name="org.jboss.as.web"/&gt;
        &lt;module name="org.jboss.security.xacml"/&gt;
        &lt;module name="org.picketbox"/&gt;
        &lt;module name="javax.xml.ws.api"/&gt;
        &lt;module name="org.apache.log4j"/&gt;
        &lt;module name="org.apache.santuario.xmlsec"/&gt;
    &lt;/dependencies&gt;
&lt;/module&gt;
  </pre>

