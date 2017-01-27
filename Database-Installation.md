
##Setup environment

To setup environment automatically one just sources one of `environment.XXX` script located in rcdb root directory. 

```	
source environment.bash      # for bash
source environment.csh       # for csh
source environment.zsh       # for zsh
source environment.fish      # for fish
```



##Create MySQL(MariaDB) database
 
Create database structure: 
 
    mysql -u root -p < schema.mysql.sql
    
Create user and give privilegies:
    
    mysql -u root -p
    CREATE USER rcdb;
    GRANT ALL PRIVILEGES ON rcdb.* TO 'rcdb'@'localhost';



