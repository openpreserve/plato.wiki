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
* Create database user plato identified by password plato 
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
