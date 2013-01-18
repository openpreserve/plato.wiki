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
* Set UTF8 as a default encoding/collation. Check appropriate MySQL 5.X reference manual for instruction on how to do this. There were some changes so it might not be the same for all versions. 

#### Configuration
* Make the following changes in your MySQL config file (on Linux it is my.cnf and on Windows my.ini)
  <pre>
   #in the Server Section [mysqld] 
    max_allowed_packet = 128M
    max_sp_recursion_depth = 255
    thread_stack = 512K
  </pre> 
* Restart MySQL server 

### Set up database for Planning Suite

Switch to the _tools_ directory, there you will find the script setup-database.sh
It creates DB users and databases for IDP and Plato, and prepares a config file for your JBoss AS 7 server. 
After you have run it
   `./setup-database.sh <MySql root password> <Plato DB password> <IDP DB password>`

you will find two new files in this directory: standalone.xml for your production environment, adjust it to your needs, and additionally standalone-test.xml.

***
## Install and setup JBoss AS

* Download and install JBoss AS 7.1.0.Final. (Do NOT use JBoss AS 7.1.1.Final, as there are issues with the included JSF implementation, until you want to replace the corresponding modules yourself)
* Setup JBOSS_HOME variabale.
* Download mysql-connector for java from here : [http://dev.mysql.com/downloads/mirror.php?id=407824](http://dev.mysql.com/downloads/mirror.php?id=407824)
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

* Copy the file standalone.xml you have generated during database setup to  [JBOSS_HOME]/standalone/configuration/standalone.xml

***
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

### Build and deploy 
* Install maven version 3 .
* Install git client .
* Clone Plato source from the Github 
  <pre>
   git clone git@github.com:openplanets/plato.git
  </pre>
* Use the integration branch. 
* Go into the plato folder and execute following commands : 
  <pre>
   mvn clean
   mvn package -Dsp.domain=your.planningsuite.domain.org -Didp.domain=your.idp.domain.org -DjbossHomeTest=&lt;JBOSS_HOME_TEST&gt;
  </pre>

Where you have to replace &lt;JBOSS_HOME_TEST&gt; with the actual path to your local JBoss server used for testing. 
(To setup the test server make a copy of the already configured main instance and adjust the used databases and passwords in standalone.xml.)

You could also skip tests by appending -Dmaven.test.skip, _but this is NOT recommended_

  <pre>
   mvn clean
   mvn package -Dsp.domain=your.planningsuite.domain.org -Didp.domain=your.idp.domain.org -Dmaven.test.skip
  </pre>

_If you are building plato for local usage and test you can skip the *.domain maven parameters in the command above as they default to localhost_

* The generated artifacts are in the folder: planningsuite-ear/target/ 
  As there is a bug in the maven-war plugin, you cannot deploy the exploded archives, but you have to use the war and ear files instead: 

* Copy planningsuite-ear/target/planningsuite-ear.ear to your JBoss deploy folder
* Copy idp/target/idp.war to your JBoss deploy folder.

* NOTE: The Knowledge Browser depends on extra database objects to function properly.
  If your database is set up for the first time, please:
  * Edit the file planningsuite-ear/src/main/application/META-INF/persistence.xml and set hibernate.hbm2dll.auto to 'create'
  * Generate plannginsuite-ear and deploy it to JBoss (like described above)
  * Change hibernate.hbm2dll.auto back to 'update' (This is IMPORTANT, otherwise the database gets re-created with each start - and your data lost)
  * Generate plannginsuite-ear once again and deploy it to JBoss 
  
  This setting setups the database the right way.

***

### Install required programs 
* Install FITS Tool from [http://code.google.com/p/fits](http://code.google.com/p/fits) .
* Set environment variable FITS_HOME to install directory. 

Next steps are only if you will use Minimee services .

* Install all tools you want to use.
* Configure them by editing the files miniMEE-tool-configs.xml and miniMEE-actions.xml in the directory minimee/src/main/resources/data/services/

***

### Configure Plato
Some aspects of Plato can be configured using configuration files. See [Plato configuration](https://github.com/openplanets/plato/wiki/Plato-configuration) for further information.

***