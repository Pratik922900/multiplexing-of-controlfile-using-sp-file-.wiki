Defination ... 

**A backup is a copy of data stored separately from the original so it can be restored if the original data is lost, corrupted, or damaged. In databases like Oracle Database, backups are essential for recovery after failure
  
TYPES OF BACKUP. 
COLD BACKUP (Offline backup)
HOT BACKUP  (ONLINE BACKUP)

COLD BACKUP . A cold backup is a backup taken when the database is completely shut down, so all files are in a consistent state.
EXAMPLE. SHUTDOWN IMMEDIATE;cp *.dbf /backup/
cp *.ctl /backup/
cp *.log /backup/ STARTUP;

HOT BACKUP . A hot backup is a backup taken while the database is running and being used, without shutting it down.
EXAMPLE. Put a tablespace in backup mode:
ALTER TABLESPACE users BEGIN BACKUP;
Copy the datafile:
cp users01.dbf /backup/
End backup mode:
ALTER TABLESPACE users END BACKUP;
 COMMANDS FOR COLD AND HOT BACKUP
-- Connect to RMAN
rman target /

-- Shutdown database
SHUTDOWN IMMEDIATE;

-- Start in mount mode
STARTUP MOUNT;

-- Take full database backup
BACKUP DATABASE;

-- Open database
ALTER DATABASE OPEN;
 HOT BACKUP COMMANDS 
-- Connect to RMAN
rman target /

-- Take online full backup with archive logs
BACKUP DATABASE PLUS ARCHIVELOG;


