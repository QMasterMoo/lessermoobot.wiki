If mysql isn't isntalled: http://www.tutorialspoint.com/mysql/mysql-installation.htm 

### as user root (or any user with enough mysql permissions) ###
User defined settings:
* \<database_name\>: The name you want the database to be
* \<username\>: MySQL username
* \<password\>: MySQL password for above username

In shell type
`mysql -p`, this will prompt you to enter your current MySQL admin/root account password and allow you to do the following.

This creates the database where we'll have all of our functions
`CREATE DATABASE lmb_<database name>;`

This creates the username for accessing the database, you can use the root/admin user but I advise making your own user to prevent possible conflicts.
`CREATE USER '<username>'@'localhost' IDENTIFIED BY '<password123>';`

This grants all the privileges for the table. I don't think there is anything malicious possible with this since it's only for the specific database.

FIX THE `
`GRANT ALL PRIVILEGES ON  `lmb\_<database name>` . * TO  '<username>'@'localhost' WITH GRANT OPTION ;` 

***

After running the commands through the mysql interface you should be able to start the bot. If errors occur make sure to check that writer.py and startupmanager.py have CHMOD 0770

