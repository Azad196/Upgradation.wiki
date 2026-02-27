# Introduction

Oracle Database 12c and Oracle Database 19c are versions of Oracle Database software.

Oracle 19c is the Long Term Release (LTR) and widely used in production environments.

Upgrading from 12c to 19c ensures:

# * Better performance
# * Improved security
# * Long-term support
# * Stability and bug fixes
# * New features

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

