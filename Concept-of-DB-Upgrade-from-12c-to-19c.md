# Introduction

Oracle Database 12c and Oracle Database 19c are versions of Oracle Database software.

Oracle 19c is the Long Term Release (LTR) and widely used in production environments.

Upgrading from 12c to 19c ensures:

* Better performance
* Improved security
* Long-term support
* Stability and bug fixes
* New features

# Why Upgrade from 12c to 19c?

## End of Support

Oracle 12c has limited support, while 19c is the stable long-term supported release.

## Performance Improvements

* Automatic Indexing
* Real-Time Statistics
* Better Optimizer features

## Security Enhancements

* Stronger password policies
* Improved encryption
* Unified auditing improvements

## Multitenant Architecture Enhancement

* 12c introduced CDB/PDB
* 19c made it more stable and optimized

# Types of Upgrade Methods

## In-Place Upgrade

* Upgrade existing Oracle Home
* Uses DBUA or manual method
* Database remains on same server

## Out-of-Place Upgrade (Recommended)

* Install 19c in new Oracle Home
* Upgrade database
* Safer and rollback possible

## Upgrade Tools

### (A) DBUA (Database Upgrade Assistant)

GUI-based upgrade tool.

### (B) Manual Upgrade

Using:

* preupgrade.jar
* catctl.pl
* catupgrd.sql

### (C) AutoUpgrade Tool (Recommended in 19c)

Located in:
```bash
$ORACLE_HOME/rdbms/admin/autoupgrade.jar
```

It automates:

* Pre-checks
* Upgrade
* Post-upgrade tasks

# Pre-Upgrade Steps

Before upgrading, DBA must:

## Check Database Version
```bash
SELECT * FROM v$version;
```
## Run Pre-Upgrade Tool
```bash
java -jar preupgrade.jar
```

Generates:

* preupgrade.log
* fixup scripts

## Check Invalid Objects
```bash
SELECT count(*) FROM dba_objects WHERE status='INVALID';
```
## Take Full Backup

* RMAN backup
* Controlfile backup
* Parameter file backup

## Check Tablespace Size

Ensure `SYSTEM`, `SYSAUX`, `TEMP` have enough space.

# Upgrade Process (Out-of-Place Example)
## Step 1: Install Oracle 19c Software

Do not create database.

## Step 2: Set Environment
```bash
export ORACLE_HOME=/u01/app/oracle/product/19c
export ORACLE_SID=ORCL
```
## Step 3: Run AutoUpgrade
```bash
java -jar autoupgrade.jar -config config.txt -mode deploy
```
## Step 4: Monitor Upgrade
```bash
java -jar autoupgrade.jar -config config.txt -mode analyze
```

# Post-Upgrade Tasks
## Recompile Invalid Objects
```bash
@?/rdbms/admin/utlrp.sql
```
## Gather Dictionary Stats
```bash
EXEC DBMS_STATS.GATHER_DICTIONARY_STATS;
```
## Check Component Status
```bash
SELECT comp_name, status FROM dba_registry;
```
## Remove Old Oracle Home (After Confirmation)

# Important Considerations

* Check COMPATIBLE parameter
* Check deprecated parameters
* Check timezone version
* Test application compatibility
* Perform upgrade in UAT before Production

# New Features in 19c

* Automatic Indexing
* Hybrid Partitioned Tables
* Active Data Guard DML Redirect
* Improved Data Guard Broker
* Real-Time Statistics
* Automatic SQL Plan Management

# Risks During Upgrade

* Invalid objects
* Application failure
* Insufficient space
* Deprecated parameters
* Timezone mismatch

## Mitigation:

* Always take backup
* Perform testing
* Use out-of-place method

# Conclusion

Upgrading from Oracle 12c to Oracle 19c is essential for:

* Stability
* Security
* Performance
* Long-term support

The recommended method is `Out-of-Place Upgrade using AutoUpgrade Tool` because it is safe, automated, and production-friendly.