To setup the planning tool Plato on your local machine you need to follow several steps: 

1. Install and setup MySQL server 
2. Install and setup JBoss AS
3. Install and setup PicketLink 
4. Build and deploy Plato
5. Install required programs 


***

## Prepare the Database

### Install and setup MySQL server 
* Install MySQL 5 Server (tested on distribution 5.1.54)
* Set UTF8 as a default encoding/collation. 
  Check appropriate MySQL 5.X reference manual for instruction on how to do this. There were some changes so it might not be the same for all versions. 

#### Configuration
* Make the following changes in your MySQL config file (on Linux it is my.cnf and on Windows my.ini)
  <pre>
   #in the Server Section [mysqld] 
    max_allowed_packet = 128M
    max_sp_recursion_depth = 255
    thread_stack = 512K
  </pre> 
* Restart MySQL server 

### Setup Database for Planning Suite
If you run Planning Suite and IDP on the same domain, you can use a predefined script:

Switch to the _tools_ directory, there you will find the script setup-database.sh.
It creates DB users and databases for IDP and Plato, and prepares a config file for your JBoss AS 7 server. 
After you have run it via
   `./setup-database.sh <MySql root password> <Plato DB password> <IDP DB password>`

you will find two new files in this directory: standalone.xml for your production environment, adjust it to your needs, and additionally standalone-test.xml - the configuration for your test server.

***
## Install and setup JBoss AS 7

* Download and install JBoss AS 7.1.0.Final. (Do NOT use JBoss AS 7.1.1.Final, as there are [issues with the included JSF implementation] (https://issues.jboss.org/browse/AS7-4366), unless you want to replace the corresponding modules yourself)
* Copy the file standalone.xml you have generated during database setup to  [JBOSS_HOME]/standalone/configuration/standalone.xml

***
### Install MySQL Drivers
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

### Setup Test Server
To setup the test server make a copy of the already configured main instance, replace the standalone.xml with the generated standalone-test.xml, and rename it to standalone.xml.

## Build and Deploy 
* Install maven version 3 .
* Install git client .
* Clone Plato source from the Github 
  <pre>
   git clone git@github.com:openplanets/plato.git
  </pre>
* Go into the folder plato and start the build process: 
  <pre>
   mvn clean install -Dsp.domain=your.planningsuite.domain.org -Didp.domain=your.idp.domain.org -DjbossHomeTest=&lt;JBOSS_HOME_TEST&gt;
  </pre>
  Parameters:
  * sp.domain: the domain where Planning Suite will be available (defaults to _localhost_)
  * idp.domain: the domain where your identity provider will be available(defaults to _localhost_)
  * jbossHomeTest: the path to your local JBoss server  used for testing
    Note: you can skip this parameter if you also skip all tests via _-DskipTests_

* The generated artifacts are in the _target_ sub-folders of planningsuite-ear and idp
  You have to use the war and ear files. (you cannot deploy the exploded archives, because there is a bug in the maven-war plugin)

* Copy planningsuite-ear/target/planningsuite-ear.ear to your JBoss deployments folder
* Copy idp/target/idp.war to your JBoss deployments folder.

* NOTE: If your database is set up for the first time, you have to:
  * Edit the file planningsuite-ear/src/main/application/META-INF/persistence.xml and set hibernate.hbm2dll.auto to _create_
  * Generate plannginsuite-ear.ear and deploy it to JBoss (like described above)
  * Change hibernate.hbm2dll.auto back to _update_ 
    This is **important**, otherwise the database gets re-created with each start - and your data gets lost
  * Generate plannginsuite-ear.ear once again and deploy it to JBoss 
  
***

## Install required programs 
### FITS
* Install FITS Tool from [http://code.google.com/p/fits](http://code.google.com/p/fits) .
* Set environment variable FITS_HOME to install directory. 

### Minimee
Only necessary, if you want to use Minimee services
* Install all tools you want to use on your server.
* Configure tool and services in the files tool-configs.xml and actions-config.xml.
  You can find examples in minimee/src/main/resources/data/services/
***

### Configure Plato
Some aspects of Plato can be configured using configuration files. See [Plato configuration](https://github.com/openplanets/plato/wiki/Plato-configuration) for further information.

***