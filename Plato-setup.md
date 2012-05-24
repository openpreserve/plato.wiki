To setup the planning tool Plato on your local machine you need to follow several steps: 

1. Install and setup MySQL server 
2. Install and setup JBoss AS
3. Build and deploy Plato


***

### Install and setup MySQL server 
* Install MySQL 5 Server (tested on distribution 5.1.54)
* Set UTF8 as a default encoding/collation. Check appropriate MySQL 5.X reference manual for instruction on how to do this. There were some changes so it might not be the same for all versions. 
* Login as a root in MySQL 
  <pre>
    mysql -u root -p 
  </pre>
* Create database user USER identified by password PASS 
  <pre>
    mysql> create user USER identified by 'PASS';
  </pre>
* Create database platodb7
  <pre>
   mysql> create database platodb7;
  </pre>
* Grant all privileges on database platodb7 to user USER 
  <pre>
   mysql> grant all privileges on platodb7.* to USER;
  </pre>
* Create database platodb7test (this step is necessary to enable successful completion of the tests) 
  <pre>
   mysql> create database platodb7test;
  </pre>
* Grant all privileges on database platodb7test to user USER 
  <pre>
   mysql> grant all privileges on platodb7test.* to USER;
  </pre>
* Make the following changes in your MySQL config file (on Linux it is my.cnf and on Windows my.ini)
  <pre>
   #in the Server Section [mysqld] 
    max_allowed_packet = 128M
    max_sp_recursion_depth = 255
    thread_stack = 512K
  </pre> 
* Restart MySQL server 

***
### Install and setup JBoss AS

* Download and install JBoss AS 7.1.0.Final. Because of some bugs Plato is currently not able to run on JBoss AS 7.1.1.Final. 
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