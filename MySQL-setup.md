If mysql isn't isntalled: http://www.tutorialspoint.com/mysql/mysql-installation.htm 

### as user root (or any user with enough mysql permissions) ###
User defined settings:
* \<database_name\>: The name you want the database to be
* \<username\>: MySQL username
* \<password\>: MySQL password for above username

`mysql -p`

`CREATE DATABASE lmb_<database name>;`

`CREATE USER '<username>'@'localhost' IDENTIFIED BY '<password123>';`

`GRANT ALL PRIVILEGES ON  `lmb\_<database name>` . * TO  '<username>'@'localhost' WITH GRANT OPTION ;` 

