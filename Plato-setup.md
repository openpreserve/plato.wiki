To setup the planning tool Plato on your local machine you need to follow several steps: 

1. Install and setup MySQL server 
2. Install and setup JBoss AS
3. Install and setup PicketLink 
4. Build and deploy Plato
5. Install required programs 


***

## Install and setup MySQL server 
* Install MySQL 5 Server (tested on distribution 5.1.54)
* Set UTF8 as a default encoding/collation. Check appropriate MySQL 5.X reference manual for instruction on how to do this. There were some changes so it might not be the same for all versions. 

### Configuration
* Make the following changes in your MySQL config file (on Linux it is my.cnf and on Windows my.ini)
  <pre>
   #in the Server Section [mysqld] 
    max_allowed_packet = 128M
    max_sp_recursion_depth = 255
    thread_stack = 512K
  </pre> 
* Restart MySQL server 
* Login as a root in MySQL 
  <pre>
    mysql -u root -p 
  </pre>

### Set up database for Planning Suite
* Create database user plato identified by password 'plato'. 
  **Choose a different password for production environments!**
  <pre>
    mysql> create user plato identified by 'plato';
  </pre>
* Create database platodb7
  <pre>
   mysql> create database platodb7;
  </pre>
* Grant all privileges on database platodb7 to user plato 
  <pre>
   mysql> grant all privileges on platodb7.* to plato;
  </pre>
* Create database platodb7test (this step is necessary to enable successful completion of the tests) 
  <pre>
   mysql> create database platodb7test;
  </pre>
* Grant all privileges on database platodb7test to user plato 
  <pre>
   mysql> grant all privileges on platodb7test.* to plato;
  </pre>

### Set up database for IDP
**Choose a different password for production environments!**
* Create a database user for IDP
  <pre>
    mysql> create user idp identified by 'idp';
  </pre>
* Create database idpdb
  <pre>
   mysql> create database idpdb;
  </pre>
* Grant all privileges on database idpdb to user idp 
  <pre>
   mysql> grant all privileges on idpdb.* to idp;
  </pre>

***
### Install and setup JBoss AS

* Download and install JBoss AS 7.1.0.Final. (Do NOT use JBoss AS 7.1.1.Final, as there are issues with the included JSF implementation)
* Setup JBOSS_HOME variabale.
* Download mysql-connector for java from here : [http://dev.mysql.com/downloads/mirror.php?id=407824](a. http://dev.mysql.com/downloads/mirror.php?id=407824)
* Create a file module.xml in modules/com/mysql/main directory in JBOSS_HOME directory. 
* Add the following content to the module.xml file :
  <pre>
    &lt;?xml version="1.0" encoding="UTF-8"?&gt;
      &lt;module xmlns="urn:jboss:module:1.0" name="com.mysql"&gt;
        &lt;resources&gt;
          &lt;resource-root path="mysql-connector-java-5.1.20-bin.jar"/&gt;
        &lt;/resources&gt;
        &lt;dependencies&gt;
          &lt;module name="javax.api"/&gt;
        &lt;/dependencies&gt;
      &lt;/module&gt;
</pre>
* Copy the file mysql-connector-java-5.1.20-bin.jar from the downloaded archive into this directory.
* JBoss needs to know about the database so go to the standalone.xml in folder standalone/configuration. 
* Add the following datasources in the &lt;subsystem xmlns="urn:jboss:domain:datasources:1.0"&lt;datasources&gt; section :

  **For Planning Suite**
 <pre>
&lt;datasource jta="true" jndi-name="java:jboss/datasources/platoDatasource" pool-name="platoDatasource" enabled="true" use-java-context="true" use-ccm="true"&gt;
                    &lt;connection-url&gt;jdbc:mysql://localhost:3306/platodb7?useUnicode=true&amp;amp;connectionCollation=utf8_general_ci&amp;amp;characterSetResults=utf8&amp;amp;characterEncoding=UTF-8&lt;/connection-url&gt;
                    &lt;driver&gt;mysql&lt;/driver&gt;
                    &lt;transaction-isolation&gt;TRANSACTION_READ_COMMITTED&lt;/transaction-isolation&gt;
                    &lt;pool&gt;
                        &lt;min-pool-size&gt;1&lt;/min-pool-size&gt;
                        &lt;max-pool-size&gt;20&lt;/max-pool-size&gt;
                        &lt;prefill&gt;true&lt;/prefill&gt;
                        &lt;use-strict-min&gt;false&lt;/use-strict-min&gt;
                        &lt;flush-strategy&gt;FailingConnectionOnly&lt;/flush-strategy&gt;
                    &lt;/pool&gt;
                    &lt;security&gt;
                        &lt;user-name&gt;plato&lt;/user-name&gt;
                        &lt;password&gt;plato&lt;/password&gt;
                    &lt;/security&gt;
                    &lt;validation&gt;
                        &lt;validate-on-match&gt;false&lt;/validate-on-match&gt;
                        &lt;background-validation&gt;false&lt;/background-validation&gt;
                        &lt;use-fast-fail&gt;false&lt;/use-fast-fail&gt;
                    &lt;/validation&gt;
                    &lt;statement&gt;
                        &lt;prepared-statement-cache-size&gt;500&lt;/prepared-statement-cache-size&gt;
                        &lt;share-prepared-statements&gt;Ltrue&lt;/share-prepared-statements&gt;
                    &lt;/statement&gt;
                &lt;/datasource&gt;
  </pre>
  **For IDP:**
  <pre>
&lt;datasource jta="true" jndi-name="java:jboss/datasources/idpDatasource" pool-name="idpDatasource" enabled="true" use-java-context="true" use-ccm="true"&gt;
                    &lt;connection-url&gt;jdbc:mysql://localhost:3306/idpdb?useUnicode=true&amp;amp;connectionCollation=utf8_general_ci&amp;amp;characterSetResults=utf8&amp;amp;characterEncoding=UTF-8&lt;/connection-url&gt;
                    &lt;driver&gt;mysql&lt;/driver&gt;
                    &lt;transaction-isolation&gt;TRANSACTION_READ_COMMITTED&lt;/transaction-isolation&gt;
                    &lt;pool&gt;
                        &lt;min-pool-size&gt;1&lt;/min-pool-size&gt;
                        &lt;max-pool-size&gt;20&lt;/max-pool-size&gt;
                        &lt;prefill&gt;true&lt;/prefill&gt;
                        &lt;use-strict-min&gt;false&lt;/use-strict-min&gt;
                        &lt;flush-strategy&gt;FailingConnectionOnly&lt;/flush-strategy&gt;
                    &lt;/pool&gt;
                    &lt;security&gt;
                        &lt;user-name&gt;idp&lt;/user-name&gt;
                        &lt;password&gt;idp&lt;/password&gt;
                    &lt;/security&gt;
                    &lt;validation&gt;
                        &lt;validate-on-match&gt;false&lt;/validate-on-match&gt;
                        &lt;background-validation&gt;false&lt;/background-validation&gt;
                        &lt;use-fast-fail&gt;false&lt;/use-fast-fail&gt;
                    &lt;/validation&gt;
                    &lt;statement&gt;
                        &lt;prepared-statement-cache-size&gt;500&lt;/prepared-statement-cache-size&gt;
                        &lt;share-prepared-statements&gt;Ltrue&lt;/share-prepared-statements&gt;
                    &lt;/statement&gt;
                &lt;/datasource&gt;
  </pre>
* Under drivers section add: 
  <pre> 
    &lt;driver name="mysql" module="com.mysql"/&gt;
  </pre>

* Under &lt;subsystem xmlns="urn:jboss:domain:deployment-scanner:1.1"&gt; add the attribute deployment-timeout="300" to the deployment-scanner tag: 
  <pre>
   &lt;deployment-scanner path="deployments" relative-to="jboss.server.base.dir" scan-interval="5000" deployment-timeout="300"/&gt;
  </pre>

* Some of the pages in Plato use big forms which can cause problems (exceptions) when they are validated. To avoid this add following lines in standalone.xml after the &lt;extensions&gt;...&lt;/extensions&gt; part. 
 <pre>
      &lt;system-properties&gt;
        &lt;property name="org.apache.tomcat.util.http.Parameters.MAX_COUNT" value="10000"/&gt;
      &lt;/system-properties&gt;
 </pre>

***
### Install and setup PicketLink 
* Go to the modules/org/picketlink/main directory and delete all jar files in it.
* Download Picketlink 2.0.3.jars fro JBoss AS 7.1.x here : [http://dl.dropbox.com/u/20060733/picketlink-jars-as7-2.0.3.Final.zip](http://dl.dropbox.com/u/20060733/picketlink-jars-as7-2.0.3.Final.zip)
* Copy all Picketlink 2.0.3 jars into modules/org/picketlink/main directory
* In modules/org/picketlink/main do the following changes to the module.xml file :
   <pre> 
    &lt;module xmlns="urn:jboss:module:1.1" name="org.picketlink"&gt;
                             &lt;resources&gt;
                                      &lt;resource-root path="picketlink-fed-2.0.3.Final.jar"/&gt;
                                      &lt;resource-root path="picketlink-bindings-2.0.3.Final.jar"/&gt;
                                      &lt;resource-root path="picketlink-bindings-jboss-2.0.3.Final.jar"/&gt;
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
                                      &lt;module name="sun.jdk"/&gt;
                             &lt;/dependencies&gt;
                    &lt;/module&gt;
  </pre>
* In modules/sun/jdk/main edit module.xml file : 
  <pre>
  &lt;module xmlns="urn:jboss:module:1.1" name="sun.jdk"&gt;
                         &lt;resources&gt;
                              ...
                         &lt;/resources&gt;
                         &lt;dependencies&gt;
                              &lt;system export="true"&gt;
                                   &lt;paths&gt;
                                        ...
                                        &lt;!-- Add this lines --&gt;
                                        &lt;path name="javax/xml/crypto/dsig"/&gt;
                                        &lt;path name="javax/xml/crypto"/&gt;
                                        &lt;path name="javax/xml/crypto/dsig/dom"/&gt;
                                        &lt;path name="javax/xml/crypto/dsig/keyinfo"/&gt;
                                        &lt;path name="com/sun/org/apache/xml/internal/security/transforms/implementations"/&gt;
                                        &lt;path name="org/jcp/xml/dsig/internal/dom"/&gt;                                       
                                   &lt;/paths&gt;
                              &lt;/system&gt;
                         &lt;/dependencies&gt;
                    &lt;/module&gt;
 </pre>   
* In standalone.xml file add the following security-domains to the &lt;subsystem xmlns="urn:jboss:domain:security:1.1"&gt;, &lt;security-domains&gt; . 
  <pre> 
   &lt;security-domain name="idp" cache-type="default"&gt;
                    &lt;authentication&gt;
                        &lt;login-module code="org.jboss.security.auth.spi.DatabaseServerLoginModule" flag="required"&gt;
                            &lt;module-option name="unauthenticatedIdentity" value="guest"/&gt;
                            &lt;module-option name="dsJndiName" value="java:jboss/datasources/idpDatasource"/&gt;
                            &lt;module-option name="principalsQuery" value="SELECT password FROM IdpUser WHERE username=?"/&gt;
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

***
### Build and deploy 
* Install maven version 3 .
* Install git client .
* Clone Plato source from the Github 
  <pre>
   git clone git@github.com:openplanets/plato.git
  </pre>
* The required library flanagan is not included in a public maven repository, you have to add it manually to your local repository.
  Open a Command line shell, go into the plato/plato-model folder and execute the following command
  <pre>
     mvn install:install-file -DgroupId=flanagan -DartifactId=flanagan -Dversion=1.0 -Dfile=lib/flanagan.jar -Dpackaging=jar
  </pre>
* Go into the plato folder and execute following commands : 
  <pre>
   mvn clean
   mvn package -Dsp.domain=[domain of service provider (plato/kbrowser/...)] -Didp.domain=[domain of identity provider] -Dmaven.test.skip
  </pre>


* Copy the folder planningsuite-ear/target/planningsuite-ear into your JBoss deploy folder and rename it to planningsuite-ear.ear
* Add a file named planningsuite-ear.ear.dodeploy to JBoss deploy folder
* If your database is set up for the first time please edit the file planningsuite-ear.ear/META-INF/persistence.xml in your JBoss deploy folder, and set hibernate.hbm2dll.auto to create.
This setting setups the database the right way. After the first JBoss startup please set it back to update again.
* Copy the folder idp/target/idp into your JBoss deploy folder and rename it to idp.war.
* Add a file named idp.war.dodeploy to JBoss deploy folder
* If your database is set up for the first time please edit the file idp.war/WEB-INF/classes/META-INF/persistence.xml in your JBoss deploy folder, and set hibernate.hbm2dll.auto to create.
This setting setups the database the right way. After the first JBoss startup please set it back to update again.

***

### Install required programs 
* Instal FITS Tool from [http://code.google.com/p/fits](http://code.google.com/p/fits) .
* Set environment variable FITS_HOME to install directory. 

Next steps are only if you will use Minimee services .

* Install all tools you want to use.
* Configure them by editing the files miniMEE-tool-configs.xml and miniMEE-actions.xml in the directory minimee/src/main/resources/data/services/

***