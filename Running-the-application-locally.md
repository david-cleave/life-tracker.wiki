You will need to create a website in your local IIS for the web application. You will need to create a hosts file entry pointing to 127.0.0.1.

You will need a local database with a name, login and user corresponding to those mentioned in the connection string DatabaseConnection in the application's web.config file. The database will need to accept SQL Server Authentication, not just Windows Authentication.

You could use the following script to add the login, database and user:

USE master
CREATE DATABASE LifeTracker
GO

CREATE LOGIN LifeTracker WITH PASSWORD='LifeTracker123'
GO

USE LifeTracker
declare @db sysname;
set @db = db_name();
EXEC sp_defaultdb LifeTracker, @db

CREATE USER LifeTracker
EXEC sp_addrolemember 'db_owner', 'LifeTracker' -- Deprecated; use ALTER ROLE in SQL Server 2014+
GO

Alternatively, you could just change the connection string DefaultConnection to point to any database you like.