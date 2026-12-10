+++
title = 'PDB Hot Cloning and Data Guard Standby Databases'
date = 2026-12-10T17:56:49+01:00
draft = false
summary = """
After hot cloning a local PDB on the primary database, the physical standby 
database does not get the data files of the new PDB. You have to take a few 
extra steps to make this PDB available on the standby database.
"""
tags = ["pdb", "clone", "standby", "data guard"]
+++


## PDB Hot Clone & Data Guard

You can clone a local PDB *online* if the CDB runs in *ARCHIVELOG* mode and 
uses local undo. The source PDB can stay open in *read/write* mode and remain 
in use during cloning. This is called **hot cloning**.

If you do this on the primary database of a Data Guard configuration, the 
standby database does not automatically get the data files of the new PDB. 
You have to copy them to the standby and enable recovery for this PDB yourself.

For this example, I use the single-instance database *PDBTEST*, with the 
primary on host *bol8db1* and the physical standby on host *bol8db2*.

Here is the Data Guard Broker configuration:

```
DGMGRL> show configuration;

Configuration - pdbtest_dg

  Protection Mode: MaxPerformance
  Members:
  pdbtest_db1 - Primary database
    pdbtest_db2 - Physical standby database 

Fast-Start Failover:  Disabled

Configuration Status:
SUCCESS   (status updated 36 seconds ago)
```

### Cloning a New PDB

#### Read-Only Source PDB

##### Primary Database

First, let's clone the PDB while the source PDB is open **READ ONLY**.

```
SQL> show pdbs

    CON_ID CON_NAME			  OPEN MODE  RESTRICTED
---------- ------------------------------ ---------- ----------
	 2 PDB$SEED			  READ ONLY  NO
	 3 PDBTEST_PDB1 		  READ WRITE NO
SQL> alter pluggable database PDBTEST_PDB1 close;

Pluggable database altered.

SQL> alter pluggable database PDBTEST_PDB1 open read only;

Pluggable database altered.

SQL> show pdbs

    CON_ID CON_NAME			  OPEN MODE  RESTRICTED
---------- ------------------------------ ---------- ----------
	 2 PDB$SEED			  READ ONLY  NO
	 3 PDBTEST_PDB1 		  READ ONLY  NO
SQL> 

```

Now we can clone this PDB:

```
SQL> create pluggable database PDBTEST_PDB2 from PDBTEST_PDB1;

Pluggable database created.

SQL> show pdbs

    CON_ID CON_NAME			  OPEN MODE  RESTRICTED
---------- ------------------------------ ---------- ----------
	 2 PDB$SEED			  READ ONLY  NO
	 3 PDBTEST_PDB1 		  READ ONLY  NO
	 4 PDBTEST_PDB2 		  MOUNTED
SQL> alter pluggable database PDBTEST_PDB2 open;

Pluggable database altered.

SQL> show pdbs

    CON_ID CON_NAME			  OPEN MODE  RESTRICTED
---------- ------------------------------ ---------- ----------
	 2 PDB$SEED			  READ ONLY  NO
	 3 PDBTEST_PDB1 		  READ ONLY  NO
	 4 PDBTEST_PDB2 		  READ WRITE NO
SQL> 
```

##### Standby Database

```
SQL> show pdbs

    CON_ID CON_NAME			  OPEN MODE  RESTRICTED
---------- ------------------------------ ---------- ----------
	 2 PDB$SEED			  READ ONLY  NO
	 3 PDBTEST_PDB1 		  READ ONLY  NO
	 4 PDBTEST_PDB2 		  MOUNTED
SQL> alter pluggable database PDBTEST_PDB2 open read only;

Pluggable database altered.

SQL> show pdbs

    CON_ID CON_NAME			  OPEN MODE  RESTRICTED
---------- ------------------------------ ---------- ----------
	 2 PDB$SEED			  READ ONLY  NO
	 3 PDBTEST_PDB1 		  READ ONLY  NO
	 4 PDBTEST_PDB2 		  READ ONLY  NO
SQL> 

```

The standby alert log shows that redo apply copied the data files from the 
standby's own copy of the source PDB:

```
...
Recovery created pluggable database PDBTEST_PDB2
2026-12-10T19:01:23.199373+01:00
Recovery copied files for tablespace SYSTEM
Recovery successfully copied file /u01/oracle/databases/db19c/PDBTEST_DB2/624C548242C213CDE0632307A8C07C44/datafile/o1_mf_system_okot7hmz_.dbf from /u01/oracle/databases/db19c/PDBTEST_DB2/624BE74F67A10F09E0632307A8C0A833/datafile/o1_mf_system_okosh7hn_.dbf
PDBTEST_PDB2(4):Successfully added datafile 13 to media recovery
...
PDBTEST_PDB2(4):Successfully added datafile 16 to media recovery
PDBTEST_PDB2(4):Datafile #16: '/u01/oracle/databases/db19c/PDBTEST_DB2/624C548242C213CDE0632307A8C07C44/datafile/o1_mf_users_okot7hn4_.dbf'
2026-12-10T19:02:52.825672+01:00
Resize operation completed for file# 3, fname /u01/oracle/databases/db19c/PDBTEST_DB2/datafile/o1_mf_sysaux_okosgnf2_.dbf, old size 921600K, new size 962560K
2026-12-10T19:03:27.258167+01:00
alter pluggable database PDBTEST_PDB2 open read only
2026-12-10T19:03:27.259404+01:00
PDBTEST_PDB2(4):Pluggable database PDBTEST_PDB2 opening in read only
...
PDBTEST_PDB2(4):Opening pdb with no Resource Manager plan active
Pluggable database PDBTEST_PDB2 opened read only
Completed: alter pluggable database PDBTEST_PDB2 open read only
```

So if the source PDB is open **READ ONLY**, the new PDB works on the standby 
database without any extra steps.

#### Read-Write Source PDB

##### Primary Database

Now let's clone the PDB while the source PDB is open **READ WRITE** 
(*hot cloning*).

```
SQL> show pdbs        

    CON_ID CON_NAME			  OPEN MODE  RESTRICTED
---------- ------------------------------ ---------- ----------
	 2 PDB$SEED			  READ ONLY  NO
	 3 PDBTEST_PDB1 		  READ WRITE NO
	 4 PDBTEST_PDB2 		  READ WRITE NO
SQL> create pluggable database PDBTEST_PDB3 from PDBTEST_PDB1;

Pluggable database created.

SQL> show pdbs     

    CON_ID CON_NAME			  OPEN MODE  RESTRICTED
---------- ------------------------------ ---------- ----------
	 2 PDB$SEED			  READ ONLY  NO
	 3 PDBTEST_PDB1 		  READ WRITE NO
	 4 PDBTEST_PDB2 		  READ WRITE NO
	 5 PDBTEST_PDB3 		  MOUNTED
SQL> alter pluggable database PDBTEST_PDB3 open;

Pluggable database altered.

SQL> show pdbs

    CON_ID CON_NAME			  OPEN MODE  RESTRICTED
---------- ------------------------------ ---------- ----------
	 2 PDB$SEED			  READ ONLY  NO
	 3 PDBTEST_PDB1 		  READ WRITE NO
	 4 PDBTEST_PDB2 		  READ WRITE NO
	 5 PDBTEST_PDB3 		  READ WRITE NO
SQL> 
```

##### Standby Database

```
SQL> show pdbs

    CON_ID CON_NAME			  OPEN MODE  RESTRICTED
---------- ------------------------------ ---------- ----------
	 2 PDB$SEED			  READ ONLY  NO
	 3 PDBTEST_PDB1 		  READ ONLY  NO
	 4 PDBTEST_PDB2 		  READ ONLY  NO
	 5 PDBTEST_PDB3 		  MOUNTED
SQL> alter pluggable database PDBTEST_PDB3 open read only;
alter pluggable database PDBTEST_PDB3 open read only
*
ERROR at line 1:
ORA-01111: name for data file 17 is unknown - rename to correct file


SQL> 
```

The alert log explains why: the PDB exists in the standby control file, but 
its data files were skipped and added as `UNNAMED` files.

```
Recovery created pluggable database PDBTEST_PDB3
PDBTEST_PDB3(5):Tablespace-SYSTEM during PDB create skipped since source is in r/w mode or this is a refresh clone
PDBTEST_PDB3(5):File #17 added to control file as 'UNNAMED00017'. Originally created as:
PDBTEST_PDB3(5):'/u01/oracle/databases/db19c/PDBTEST_DB1/624C548242C713CDE0632307A8C07C44/datafile/o1_mf_system_okotr1yr_.dbf'
PDBTEST_PDB3(5):because the pluggable database was created with nostandby
PDBTEST_PDB3(5):or the tablespace belonging to the pluggable database is
PDBTEST_PDB3(5):offline.
...
2026-12-10T19:12:23.617640+01:00
alter pluggable database PDBTEST_PDB3 open read only
2026-12-10T19:12:23.618132+01:00
PDBTEST_PDB3(5):Pluggable database PDBTEST_PDB3 opening in read only
PDBTEST_PDB3(5):SUPLOG: Initialize PDB SUPLOG SGA, old value 0x0, new value 0x18
PDBTEST_PDB3(5):Error 1111 during pluggable database PDBTEST_PDB3 opening in read only 
2026-12-10T19:12:23.740128+01:00
PDBTEST_PDB3(5):Errors in file /u01/oracle/diag/rdbms/pdbtest_db2/pdbtest/trace/pdbtest_ora_2749.trc:
ORA-01111: name for data file 17 is unknown - rename to correct file
2026-12-10T19:12:23.740292+01:00
Errors in file /u01/oracle/diag/rdbms/pdbtest_db2/pdbtest/trace/pdbtest_ora_2749.trc:
ORA-01111: name for data file 17 is unknown - rename to correct file
PDBTEST_PDB3(5):Pluggable database PDBTEST_PDB3 pseudo close cleaning up
PDBTEST_PDB3(5):JIT: pid 2749 requesting stop
```

##### Solution

We need to restore the data files of this PDB on the standby database from 
the primary. First, stop redo apply and restart the standby database in 
**MOUNT** mode.

On the standby database:

```
oracle@bol8db2> dgmgrl /
...    
DGMGRL> show configuration;

Configuration - pdbtest_dg

  Protection Mode: MaxPerformance
  Members:
  pdbtest_db1 - Primary database
    pdbtest_db2 - Physical standby database 

Fast-Start Failover:  Disabled

Configuration Status:
SUCCESS   (status updated 37 seconds ago)

DGMGRL> edit database pdbtest_db2 set state=apply-off;
Succeeded.
DGMGRL> exit

oracle@bol8db2> sqlplus / as sysdba
...
SQL> shutdown immediate
...
SQL> startup mount

```

This database uses **OMF**:

```
SQL> show parameter db_create_file_dest

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
db_create_file_dest		     string	 /u01/oracle/databases/db19c
SQL> 
```

That's why the RMAN script uses `SET NEWNAME ... TO NEW`: RMAN creates new 
OMF file names for the data files it restores over the network from the 
primary.

```
oracle@bol8db2> cat restore_pdb.rman 
connect target /
run
{
  allocate channel t1 device type disk;
  allocate channel t2 device type disk;
  allocate channel t3 device type disk;
  allocate channel t4 device type disk;

  set newname for pluggable database pdbtest_pdb3 to new;
  restore pluggable database pdbtest_pdb3 
    from service 'bol8db1/pdbtest_db1.world'
    section size 512m;
  switch datafile all;
}
exit;
```

Now we can start the RMAN restore:

```
oracle@bol8db2> rman @restore_pdb.rman

Recovery Manager: Release 19.0.0.0.0 - Production on Thu Dec 10 19:23:33 2026
Version 19.31.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

RMAN> connect target *
2> run
3> {
4>   allocate channel t1 device type disk;
5>   allocate channel t2 device type disk;
6>   allocate channel t3 device type disk;
7>   allocate channel t4 device type disk;
8> 
9>   set newname for pluggable database pdbtest_pdb3 to new;
10>   restore pluggable database pdbtest_pdb3 
11>     from service 'bol8db1/pdbtest_db1.world'
12>     section size 512m;
13>   switch datafile all;
14> }
15> exit;
connected to target database: PDBTEST (DBID=426664187, not open)

using target database control file instead of recovery catalog
allocated channel: t1
channel t1: SID=264 device type=DISK

allocated channel: t2
channel t2: SID=393 device type=DISK

allocated channel: t3
channel t3: SID=10 device type=DISK

allocated channel: t4
channel t4: SID=143 device type=DISK

executing command: SET NEWNAME

Starting restore at 10-DEC-26

channel t1: starting datafile backup set restore
channel t1: using network backup set from service bol8db1/pdbtest_db1.world
channel t1: specifying datafile(s) to restore from backup set
...
datafile 20 switched to datafile copy
input datafile copy RECID=12 STAMP=1251660217 file name=/u01/oracle/databases/db19c/PDBTEST_DB2/624C548242C713CDE0632307A8C07C44/datafile/o1_mf_users_okovk9tc_.dbf
released channel: t1
released channel: t2
released channel: t3
released channel: t4

Recovery Manager complete.
```

Next, we enable recovery for this PDB on the standby database and bring its 
data files online:

```
oracle@bol8db2> cat recover_pdb.sql
set echo on

alter session set container=pdbtest_pdb3;

alter pluggable database enable recovery;
alter pluggable database datafile all online;

oracle@bol8db2> sqlplus / as sysdba
...
SQL> @recover_pdb.sql
SQL> 
SQL> alter session set container=pdbtest_pdb3;

Session altered.

SQL> 
SQL> alter pluggable database enable recovery;

Pluggable database altered.

SQL> alter pluggable database datafile all online;

Pluggable database altered.

SQL> 
```

Now we can restart redo apply with the Data Guard Broker:

```
oracle@bol8db2> dgmgrl /
...
DGMGRL> show configuration;

Configuration - pdbtest_dg

  Protection Mode: MaxPerformance
  Members:
  pdbtest_db1 - Primary database
    pdbtest_db2 - Physical standby database 

Fast-Start Failover:  Disabled

Configuration Status:
SUCCESS   (status updated 17 seconds ago)

DGMGRL> edit database pdbtest_db2 set state=apply-on;
Succeeded.
DGMGRL> 
```

Once the standby CDB is open **READ ONLY** (Active Data Guard), we can open 
the new PDB as well. On a standby database, a plain `OPEN` opens the PDB 
read only:

```
SQL> show pdbs

    CON_ID CON_NAME			  OPEN MODE  RESTRICTED
---------- ------------------------------ ---------- ----------
	 2 PDB$SEED			  READ ONLY  NO
	 3 PDBTEST_PDB1 		  READ ONLY  NO
	 4 PDBTEST_PDB2 		  READ ONLY  NO
	 5 PDBTEST_PDB3 		  MOUNTED
SQL> alter pluggable database PDBTEST_PDB3 open;

Pluggable database altered.

SQL> 
```

The alert log confirms it:

```
alter pluggable database PDBTEST_PDB3 open
2026-12-10T19:33:38.350121+01:00
PDBTEST_PDB3(5):Pluggable database PDBTEST_PDB3 opening in read only
PDBTEST_PDB3(5):SUPLOG: Initialize PDB SUPLOG SGA, old value 0x0, new value 0x18
PDBTEST_PDB3(5):Endian type of dictionary set to little
PDBTEST_PDB3(5):Undo initialization finished serial:0 start:6380200 end:6380200 diff:0 ms (0.0 seconds)
PDBTEST_PDB3(5):Database Characterset for PDBTEST_PDB3 is AL32UTF8
PDBTEST_PDB3(5):*********************************************************************
PDBTEST_PDB3(5):WARNING: The following temporary tablespaces in container(PDBTEST_PDB3)
PDBTEST_PDB3(5):         contain no files.
PDBTEST_PDB3(5):         This condition can occur when a backup controlfile has
PDBTEST_PDB3(5):         been restored.  It may be necessary to add files to these
PDBTEST_PDB3(5):         tablespaces.  That can be done using the SQL statement:
PDBTEST_PDB3(5): 
PDBTEST_PDB3(5):         ALTER TABLESPACE <tablespace_name> ADD TEMPFILE
PDBTEST_PDB3(5): 
PDBTEST_PDB3(5):         Alternatively, if these temporary tablespaces are no longer
PDBTEST_PDB3(5):         needed, then they can be dropped.
PDBTEST_PDB3(5):           Empty temporary tablespace: TEMP
PDBTEST_PDB3(5):*********************************************************************
PDBTEST_PDB3(5):SUPLOG: Set PDB SUPLOG SGA at PDB OPEN, old 0x18, new 0x0 (no suplog)
PDBTEST_PDB3(5):Opening pdb with no Resource Manager plan active
Pluggable database PDBTEST_PDB3 opened read only
Completed: alter pluggable database PDBTEST_PDB3 open
```

The warning about the empty `TEMP` tablespace is expected, because RMAN does 
not restore temp files. Queries on the standby that need temporary space 
will fail until you add a temp file inside the PDB, for example:

```
SQL> alter session set container=pdbtest_pdb3;
SQL> alter tablespace temp add tempfile size 100m;
```
