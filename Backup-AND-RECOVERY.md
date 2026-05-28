
1. WHAT IS BACKUP?
A backup in Oracle Database Administration (DBA) is a safeguarded copy of your database files used to reconstruct data in case of hardware failure, user error, or disaster. It is the foundation of data security and business continuity 

TYPES OF BACKUP 



. Cold Backup (Offline Backup)
Definition

A backup taken when the database is completely shut down.

Condition

Database must be in:

SHUTDOWN NORMAL
SHUTDOWN IMMEDIATE
SHUTDOWN TRANSACTIONAL

Features
Database is not accessible to users.
Consistent backup.
Easy recovery process.
Files Included
Datafiles
Control files
Redo log files
Parameter files

 Example
SQL> shutdown immediate;

Then copy database files using Linux command:

cp *.dbf /backup/

Advantages
Simple to take.
Recovery is easy.
No need for archived redo logs.
Disadvantages
Database downtime required.
Not suitable for 24/7 production systems.

2. 2. Hot Backup (Online Backup)
Definition

A backup taken while the database is running and users are connected.

Condition

Database must be in:

ARCHIVELOG mode 
Features
No downtime.
Database remains available to users.
Example

Put tablespace in backup mode:

ALTER TABLESPACE users BEGIN BACKUP;

Copy datafile:

Here are some practically run command for backup 
step1. how to check backup in cold backup datafile,controlfile,spfile locations 
<img width="730" height="430" alt="check datafile" src="https://github.com/user-attachments/assets/4a3434fd-71eb-4fd9-b39c-cfbcfe284733" />
 select name from v$controlfiles;
<img width="587" height="147" alt="control file" src="https://github.com/user-attachments/assets/7d4637b3-1b1a-4bc2-88bf-219fa72cc309" />
show parameter spfile;
<img width="745" height="168" alt="parmeter spfile" src="https://github.com/user-attachments/assets/9d5d3b69-44e4-47f4-bab5-f2dce55cf87b" />
WHAT IS RMAN TARGET?
RMAN is a tool while we using for backup 
step1. type command rman target/ for using tool
<img width="709" height="119" alt="list backup" src="https://github.com/user-attachments/assets/daa7396c-57dd-48b8-b494-b4b38c369394" />
then type coomand delete backup; 
<img width="808" height="228" alt="backup database" src="https://github.com/user-attachments/assets/1ba2abcb-1514-437b-a049-f8df83957456" />
BACKUP TABLESPACE USER;
<img width="1094" height="302" alt="backup tablespace users" src="https://github.com/user-attachments/assets/0be6c0b6-e68d-4ce8-96d0-d04aeac5a914" />
you can take single user file backup also 
<img width="978" height="297" alt="backup incremental level 0 database" src="https://github.com/user-attachments/assets/616bd67c-3590-403c-9213-1bf18c1443c6" />

<img width="758" height="272" alt="backup cumulative incremental level 1 database" src="https://github.com/user-attachments/assets/901429f0-0285-48dd-abe9-5d221d902e8c" />

