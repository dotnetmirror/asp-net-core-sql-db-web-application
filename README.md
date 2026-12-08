# SQLDBWebApplication



# SQL scripts
--Connect to Master 
CREATE LOGIN dnmsqluser WITH PASSWORD = 'xxxx';

---Connect to Specific databases \
CREATE USER dnmsqluser FOR LOGIN dnmsqluser;

ALTER ROLE db_datareader ADD MEMBER dnmsqluser;\
ALTER ROLE db_datawriter ADD MEMBER dnmsqluser;\

--Enable MI Account with SQL Access on data\
CREATE USER {app_servcie_name}  FROM EXTERNAL PROVIDER WITH OBJECT_ID='2bff23aa-f196-4a00-9a25-d2bcc628aebb\
ALTER ROLE db_datareader ADD MEMBER {app_servcie_name}		\
ALTER ROLE db_datawriter ADD MEMBER {app_servcie_name} ;

--Check Permissions\
SELECT name, type_desc, authentication_type_desc\
FROM sys.database_principals WHERE name = 'dnmsqlmiwebappdemo';

--alter user password if you want at db level\
ALTER USER dnmsqluser WITH PASSWORD = 'xxxx' 

--alter user password if you want at server level \
ALTER LOGIN dnmsqluser WITH PASSWORD = 'xxxx';

--drop user
DROP USER IF EXISTS dnmsqluser;

