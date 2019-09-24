RMAN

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
