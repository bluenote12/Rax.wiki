RMAN

#!/bin/bash

# . /home/oracle/danzjoer/fendtqa_1.ini

ORACLE_SID=$1

export ORACLE_SID
export ORACLE_BASE=/u01/app/oracle
export ORACLE_HOME=/u01/app/oracle/product/12.1.0/dbhome_1
export LD_LIBRARY_PATH=${ORACLE_HOME}/lib32:${ORACLE_HOME}/lib:/lib:/usr/lib:/usr/local/lib:$LD_LIBRARY_PATH
export NLS_LANG=american_america.al32utf8
export NLS_DATE_FORMAT="yyyy-mm-dd:hh24:mi:ss"
export PATH=$ORACLE_HOME/bin:$ORACLE_HOME/OPatch:$PATH

NSR_SERVER=eamodsrvnet003
NSR_CLIENT=EAMODSRVAPR040-SCAN
#NSR_DATA_VOLUME_POOL=DD_STD_01
NSR_DATA_VOLUME_POOL=DD_DB_02

### define rman channels per SID; if parameter is not set then the default is 3 ###
CHANNELS="$ORACLE_SID:4"

ARCHPOOL_PERCENT_DEFAULT=10

CATALOG_USER=rmancat
CATALOG_PASS=rman
CATALOG_DB=EMREP

unalias rm 2>> /dev/null

if [ "$ORACLE_SID" == "" ]; then
  echo "Please use OS-Account under which database is runnung !"
  exit 1
fi

LOGDATE=`date +%Y%m%d%H%M%S`
LOG=/u03/scripts/logs/${ORACLE_SID}_backup_rman_full_$LOGDATE.log
ERRORLOG=/u03/scripts/logs/${ORACLE_SID}_backup_rman_full_error_$LOGDATE.log


### check if database is running ###
ORA_PROCESS=`ps -ef | grep pmon | grep $ORACLE_SID$`
if [ "$ORA_PROCESS" == "" ]; then
  echo "==================================================="
  echo "[$ORACLE_SID] DB is down: no DB Processes found"
  echo "==================================================="
  echo "[$ORACLE_SID] DB is down: no DB Processes found" >> $LOG
  exit 1
fi

OPEN_MODE=`sqlplus -S '/ as sysdba' << EOF
set heading off pages 0 feedback off
select ltrim(open_mode) from V\\\$DATABASE;
exit;
EOF
`

### get database role (needes for standby) ###
IS_STANDBY=""
DB_ROLE=`sqlplus -S '/ as sysdba' << EOF
set heading off pages 0 feedback off
select ltrim(database_role) from V\\\$DATABASE;
exit;
EOF
`
case "$DB_ROLE" in
*PRIMARY) IS_STANDBY=0 ;;
*STANDBY) IS_STANDBY=1 ;;
*) IS_STANDBY=-1; DB_ROLE="unknown" ;;
esac

### detect dbversion for plugable handling ###
DBVERSION=`sqlplus -S '/ as sysdba' << EOF
set newpage 0 pages 0 heading off feedback off echo off
set serveroutput on
BEGIN
DBMS_OUTPUT.PUT_LINE(DBMS_DB_VERSION.VERSION);
END;
/
exit;
EOF
`

DBRELEASE=`sqlplus -S '/ as sysdba' << EOF
set newpage 0 pages 0 heading off feedback off echo off
set serveroutput on
BEGIN
DBMS_OUTPUT.PUT_LINE(DBMS_DB_VERSION.RELEASE);
END;
/
exit;
EOF
`

### output header informations ####
echo "==================================================="
echo "[$ORACLE_SID] DBVersion: $DBVERSION.$DBRELEASE"
echo "[$ORACLE_SID] Database Role: $DB_ROLE  Standby-Flag: $IS_STANDBY"
echo "[$ORACLE_SID] Multitenant: $CDB"
echo "==================================================="

### exit script if database role is unknown ###
if [ $IS_STANDBY -eq -1 ]; then
  echo "unknown DATABASE_ROLE detected !!! - EXIT" >> $LOG
  echo "unknown DATABASE_ROLE detected !!! - EXIT"
  exit 1
fi

### exit script if database role is unknown ###
if [ $IS_STANDBY -eq 1 ]; then
  echo "Standby Database detected. - EXIT" >> $LOG
  echo "Standby Database detected. - EXIT"
  exit 0
fi

### check if primary database is in red write mode ###
if [ "$DB_ROLE" == "PRIMARY" ]; then
  if [ "$OPEN_MODE" != "READ WRITE" ]; then
    echo "Open Mode: $OPEN_MODE !!! - EXIT" >> $LOG
    echo "Open Mode: $OPEN_MODE !!! - EXIT"
    exit 1


  fi
fi


cd /u03/scripts

### allocate channels dynamically from rman.conf ###
CHANNELS=${CHANNELS:=ORCL:3}
for CHCOUNT in $CHANNELS
do
  CHSID=`echo $CHCOUNT | cut -d ":" -f1`
  CHCNT=`echo $CHCOUNT | cut -d ":" -f2`
  # set max value #
  if [ $CHCNT -gt 16 ];
  then
    CHCNT=16
  fi
  if [ "$CHSID" == "$ORACLE_SID" ];
  then
    CH=$CHCNT
    CH_A=""
    CH_R=""
    break
  else
    CH=3
    CH_A=""
    CH_R=""
  fi
done
echo "Channels: $CH"
for (( c=1; c<=$CH; c++ ))
do
  CH_A="$CH_A allocate channel t$c type 'SBT_TAPE' parms='BLKSIZE=1048576';"
  CH_R="release channel t$c; $CH_R"
done

### do rman-full-backup ###
rman target / <<EOF >> $LOG
run
{
set command id to 'nsrnmo_db_${ORACLE_SID}';
$CH_A
send 'NSR_ENV=(NSR_SERVER=$NSR_SERVER,NSR_CLIENT=$NSR_CLIENT,NSR_DATA_VOLUME_POOL=$NSR_DATA_VOLUME_POOL,NSR_COMPRESSION=TRUE,NSR_MMDB_RETRY_TIME=5)';
backup full filesperset 5
format '/%d_${LOGDATE}_FULL_%s_%p_%t'
(database);
$CH_R
}
exit;
EOF

### Save RMAN-Configuration ###
rman target / <<EOF >> $LOG
SET COMMAND ID TO 'CONFIGURE_DEFAULTS_${ORACLE_SID}';
SHOW ALL;
CONFIGURE DEFAULT DEVICE TYPE TO SBT_TYPE;
CONFIGURE CHANNEL DEVICE TYPE 'SBT_TAPE' PARMS 'BLKSIZE=1048576; ENV=(NSR_SERVER=${NSR_SERVER}, NSR_CLIENT=${NSR_CLIENT}, NSR_DATA_VOLUME_POOL=${NSR_DATA_VOLUME_POOL})';
CONFIGURE DEVICE TYPE 'SBT_TAPE' PARALLELISM ${CH} BACKUP TYPE TO BACKUPSET;
SHOW ALL;
exit;
EOF
