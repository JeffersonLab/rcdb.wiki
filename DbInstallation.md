ENVIRONMENT CONFIGURATION
=========================

For Bash just run
	
	source environment.bash
	
For csh RCDB_HOME path should be set to RunConfDB directory (where are
environment.* scripts located). Then run 
	
	source environment.csh

 

MYSQL CONFIGURE
===================
 
Create database structure: 
 
    mysql -u root -p < schema.mysql.sql
    
Create user and give privilegies:
    
    mysql -u root -p
    CREATE USER rcdb;
    GRANT ALL PRIVILEGES ON rcdb.* TO 'rcdb'@'localhost';
